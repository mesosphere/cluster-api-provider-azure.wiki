I did not use the upstream GHA release workflow, because it assumes upstream branch name conventions (e.g. `release-1.13`, not `d2iq/release-1.13`).

**NOTE** These steps assume that the `origin` remote points to `github.com/mesosphere/cluster-api-provider-azure`

1. Create a branch

   ```
   BRANCH=release-1.13
   git checkout $BRANCH
   git checkout -b d2iq/$BRANCH
   ```

1.  Commit any changes

1.  Create a tag

    ```
    UPSTREAM_TAG=v1.13.1
    RELEASE_TAG=$UPSTREAM_TAG-d2iq.0
    git tag -a $RELEASE_TAG -m $RELEASE_TAG
    ```

1.  Push changes

    ```
    git push origin $BRANCH
    git push origin $RELEASE_TAG
    ```

1.  Build and push container images

    ```
    make docker-build-all\
        TAG=$RELEASE_TAG \
        REGISTRY=ghcr.io/mesosphere/cluster-api-provider-azure \
        IMAGE_NAME=cluster-api-azure-controller
    ```

1.  Publish container images

    ```
    make docker-publish-all \
        TAG=$RELEASE_TAG \
        REGISTRY=ghcr.io/mesosphere/cluster-api-provider-azure \
        IMAGE_NAME=cluster-api-azure-controller
    ```

1.  Create GitHub draft release

    We use the GitHub CLI (`gh`).

    ```
    gh release create \
        $RELEASE_TAG \
        --title $RELEASE_TAG \
        --draft=true
    ```

1.  Make release artifacts

    This writes artifacts to `out/` in the repo root.

    ```
    make release \
        PROD_REGISTRY=$REGISTRY \
        RELEASE_TAG=$RELEASE_TAG
    ```

1.  Upload release artifacts

    ```
    gh release upload $RELEASE_TAG out/*
    ```

1.  Publish draft release

    ```
    gh release edit \
        $RELEASE_TAG \
        --draft=false
    ```
