```diff
diff --git a/cloudbuild.yaml b/cloudbuild.yaml
index a7e2dbef..48ee59de 100644
--- a/cloudbuild.yaml
+++ b/cloudbuild.yaml
@@ -8,26 +8,14 @@ options:
   substitution_option: ALLOW_LOOSE
 steps:
   - name: 'gcr.io/k8s-testimages/gcb-docker-gcloud:v20200421-a2bf5f8'
-    entrypoint: 'bash'
+    entrypoint: make
     env:
     - DOCKER_CLI_EXPERIMENTAL=enabled
     - VERSION=$_GIT_TAG
     - BASE_REF=$_PULL_BASE_REF
     - HOME=/root
     args:
-    - '-c'
-    - |
-      export DOCKER_CLI_EXPERIMENTAL=enabled \
-      && gcloud auth configure-docker \
-      && docker buildx create --use --name multiarchimage-builder \
-      && docker buildx build --load -t gcr.io/$_STAGING_PROJECT/csi-node-driver-registrar:amd64-$_GIT_TAG --platform=linux/amd64 -f Dockerfile.multiarch . \
-      && docker push gcr.io/$_STAGING_PROJECT/csi-node-driver-registrar:amd64-$_GIT_TAG \
-      && docker buildx build --load -t gcr.io/$_STAGING_PROJECT/csi-node-driver-registrar:s390x-$_GIT_TAG --platform=linux/s390x -f Dockerfile.multiarch . \
-      && docker push gcr.io/$_STAGING_PROJECT/csi-node-driver-registrar:s390x-$_GIT_TAG \
-      && docker manifest create --amend gcr.io/$_STAGING_PROJECT/csi-node-driver-registrar:$_GIT_TAG \
-        gcr.io/$_STAGING_PROJECT/csi-node-driver-registrar:amd64-$_GIT_TAG \
-        gcr.io/$_STAGING_PROJECT/csi-node-driver-registrar:s390x-$_GIT_TAG \
-      && docker manifest push -p gcr.io/$_STAGING_PROJECT/csi-node-driver-registrar:$_GIT_TAG
+    - push
 substitutions:
   # _GIT_TAG will be filled with a git-based tag for the image, of the form vYYYYMMDD-hash, and
   # can be used as a substitution
@@ -35,4 +23,3 @@ substitutions:
   # _PULL_BASE_REF will contain the ref that was pushed to to trigger this build -
   # a branch like 'master' or 'release-0.2', or a tag like 'v0.2'.
   _PULL_BASE_REF: 'master'
-  _STAGING_PROJECT: 'k8s-staging-csi'

diff --git a/release-tools/build.make b/release-tools/build.make
index 5c9793c2..df30c9d2 100644
--- a/release-tools/build.make
+++ b/release-tools/build.make
@@ -20,7 +20,7 @@

 # This is the default. It can be overridden in the main Makefile after
 # including build.make.
-REGISTRY_NAME=quay.io/k8scsi
+REGISTRY_NAME=gcr.io/k8s-staging-csi

 # Can be set to -mod=vendor to ensure that the "vendor" directory is used.
 GOFLAGS_VENDOR=
@@ -69,6 +69,9 @@ endif
 # toolchain.
 BUILD_PLATFORMS =

+# To enable experimental features on the Docker daemon
+export DOCKER_CLI_EXPERIMENTAL:=enabled
+
 # This builds each command (= the sub-directories of ./cmd) for the target platform(s)
 # defined by BUILD_PLATFORMS.
 build-%: check-go-version-go
@@ -83,22 +86,20 @@ build-%: check-go-version-go
 container-%: build-%
        docker build -t $*:latest -f $(shell if [ -e ./cmd/$*/Dockerfile ]; then echo ./cmd/$*/Dockerfile; else echo Dockerfile; fi) --label revision=$(REV) .

-push-%: container-%
-       set -ex; \
-       push_image () { \
-               docker tag $*:latest $(IMAGE_NAME):$$tag; \
-               docker push $(IMAGE_NAME):$$tag; \
-       }; \
+push-%:
+       gcloud auth configure-docker
+       docker buildx create --use --name multiarchimage-builder
        for tag in $(IMAGE_TAGS); do \
-               if [ "$$tag" = "canary" ] || echo "$$tag" | grep -q -e '-canary$$'; then \
-                       : "creating or overwriting canary image"; \
-                       push_image; \
-               elif docker pull $(IMAGE_NAME):$$tag 2>&1 | tee /dev/stderr | grep -q "manifest for $(IMAGE_NAME):$$tag not found"; then \
-                       : "creating release image"; \
-                       push_image; \
-               else \
-                       : "release image $(IMAGE_NAME):$$tag already exists, skipping push"; \
-               fi; \
+                if [ "$$tag" = "canary" ] || echo "$$tag" | grep -q -e '-canary$$'; then \
+                        : "creating or overwriting canary image"; \
+                        docker buildx build --push -t $(IMAGE_NAME):$$tag --platform=linux/amd64,linux/s390x -f $(shell if [ -e ./cmd/$*/Dockerfile.multiarch ]; then echo ./cmd/$*/Dockerfile.multiarch; else echo Dockerfile.multiarch; fi) --label revision=$(REV) .; \
+                elif docker pull $(IMAGE_NAME):$$tag 2>&1 | tee /dev/stderr | grep -q "manifest for $(IMAGE_NAME):$$tag not found"; then \
+                       : "creating release image"; \
+                        docker buildx build --push -t $(IMAGE_NAME):$$tag --platform=linux/amd64,linux/s390x -f $(shell if [ -e ./cmd/$*/Dockerfile.multiarch ]; then echo ./cmd/$*/Dockerfile.multiarch; else echo Dockerfile.multiarch; fi) --label revision=$(REV) .; \
+                else \
+                        : "release image $(IMAGE_NAME):$$tag already exists, skipping push"; \
+                fi; \
        done

 build: $(CMDS:%=build-%)
```