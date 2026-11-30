---
myst:
  html_meta:
    description: "Guides for Ubuntu kernel development. Learn how to obtain source code, build kernels, test pre-release versions, and contribute to the documentation."
---

```{owners} team:ckt-docs
```

# How-to guides

These guides accompany through the various stages of building and publishing
kernel packages and components.

```{toctree}
:titlesonly:
:maxdepth: 1
:hidden:

Enable kernel source package repositories </how-to/source-code/enable-source-repositories>
Obtain and manage kernel source for an Ubuntu release using Git </how-to/source-code/obtain-kernel-source-git>
Send patches to the Ubuntu mailing-list </how-to/source-code/send-patches>
Send patches to the Linux kernel mailing-list </how-to/source-code/send-patches-upstream>
Build an Ubuntu Linux kernel </how-to/develop-customise/build-kernel>
Build an Ubuntu Linux kernel snap </how-to/develop-customise/build-kernel-snap>
Test a bug with a mainline kernel </how-to/testing-verification/test-with-mainline-kernel>
Test pre-release Ubuntu kernels </how-to/testing-verification/test-pre-release-kernels>
Rebuild a single kernel module </how-to/develop-customise/build-kernel-module>
Develop kernel modules for Ubuntu </how-to/develop-customise/develop-kernel-modules>
Contribute to kernel docs </how-to/contribute>
Kernel Bisection </how-to/testing-verification/kernel-bisection>
```

## Source code access and management

You can get access to kernel source code via `apt` or directly from the kernel Git repositories.
You can also check the formatting requirements, review process, and best practices for submitting kernel patches to the Ubuntu kernel team mailing list.

- {doc}`Enable kernel source package repositories </how-to/source-code/enable-source-repositories>`
- {doc}`Obtain kernel source for an Ubuntu release using Git </how-to/source-code/obtain-kernel-source-git>`
- {doc}`Send patches to the Ubuntu mailing-list </how-to/source-code/send-patches>`
- {doc}`Send patches to the Linux kernel mailing-list </how-to/source-code/send-patches-upstream>`

## Development and customization

The steps to build a kernel is similar but may have slightly difference configuration requirements on depending on the build package (snap, debs), platform and/or architectures.

- {doc}`Build an Ubuntu Linux kernel </how-to/develop-customise/build-kernel>`
- {doc}`Build an Ubuntu Linux kernel snap </how-to/develop-customise/build-kernel-snap>`
- {doc}`Rebuild a single kernel module </how-to/develop-customise/build-kernel-module>`
- {doc}`Develop kernel modules for Ubuntu </how-to/develop-customise/develop-kernel-modules>`

## Testing and verification

These guides relate to testing the kernel to ensure its stability and
functionality before you push or release a patch.

- [Test pre-release Ubuntu kernels](/how-to/testing-verification/test-pre-release-kernels)
- [Kernel Bisection](/how-to/testing-verification/kernel-bisection)
