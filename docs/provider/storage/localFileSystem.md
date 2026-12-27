---
title: Store files on the local file system
sidebar_label: Local file system
description: Store uploaded files in the files directory of the Turalyon server.
keywords: [Local File System, storage, provider]
authors: [UsherFall]
---

This guide explains how to store uploaded files on the file system of the Turalyon server. Turalyon stores them in its `files` directory. For example, if Turalyon runs in `/home/user/casdoor`, the files are in `/home/user/casdoor/files`.

---

#### Learning outcomes

- Add a local file system storage provider.
- Choose a path prefix.

#### What you need

- Administrator access to the Turalyon admin console

---

## Add the provider

1. In the Turalyon admin console, go to **Identity** > **Providers** and add a provider.
1. Set **Category** to `Storage` and **Type** to `Local File System`.

   ![Local file system provider](/img/providers/storage/localFileConfig.png)

1. Optionally, set **Path prefix**. Turalyon then stores the files in a subdirectory with that name.
1. Save the provider.

With a path prefix:

![Provider with a path prefix](/img/providers/storage/localFileWithPre.png)

![Files stored under the prefix](/img/providers/storage/localFileWithResult.png)

Without a path prefix:

![Provider without a path prefix](/img/providers/storage/localFileWithoutPre.png)

![Files stored without a prefix](/img/providers/storage/localFileWithoutResult.png)

:::note
In a container, mount the `files` directory on a volume. Otherwise, the files are lost when the container is replaced.
:::

## How files are served

Turalyon serves the files of this provider under the path `/files/`, for example `https://<your-casdoor-host>/files/<path-prefix>/<file-name>`. To keep an uploaded file from running script on the domain of Turalyon, it sends every file that exists there with these response headers:

| Header | Effect |
|---|---|
| `X-Content-Type-Options: nosniff` | The browser doesn't guess another content type from the content of the file |
| `Content-Security-Policy: default-src 'none'; sandbox` | A file that the browser opens directly loads nothing and runs no script |
| `Content-Disposition: attachment` | Only for active content: the browser downloads the file instead of showing it. Active content is a file with the extension `.htm`, `.html`, `.mht`, `.mhtml`, `.svg`, `.svgz`, `.swf`, `.xht`, `.xhtml`, `.xml`, `.xsl`, or `.xslt`, without regard to case |

Images in an `<img>` tag, such as avatars, still show, because the browser ignores these headers there. A path under `/files/` that doesn't exist returns the Turalyon web application with its usual headers.

## See also

- [Storage providers](/docs/provider/storage/overview)
