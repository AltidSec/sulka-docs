Release Notes
#############

Releases that share a common name are usually identical from the Sulka feature point of view, so entries may cover multiple releases that are based on different versions of Yocto.
See :ref:`Releases & Versioning` for what the version numbers tell you.

2026.12 (1.2.0 / 0.8.0)
***********************

This is the last release that supports Scarthgap.
Unlike the earlier releases, 1.2.0 and 0.8.0 are not identical: most of the new features are only in the Wrynose release, 1.2.0.
They are listed separately below.

.. important::

   Some changes in this release need action when you update:

   * Wrynose (1.2.0): dm-verity is enabled by default whenever the read-only root file system is enabled, and the build fails until ``DM_VERITY_IMAGE`` is set to your target image.
     ``kas-sulka.yml`` sets it to ``core-image-base``, so set it again if you build another image.
     The root file system image type becomes ``erofs.verity``, and a disk image that writes the plain ``erofs`` image does not boot.
     See :ref:`dm-verity`.
   * Both releases: the build now fails if ``SULKA_EXPIRE_PASSWORDS`` is enabled together with the read-only root file system, as the expired password cannot be changed and nobody can log in.
     If your partition layout keeps ``/etc`` writable, set ``SULKA_WRITABLE_PASSWORD_STORAGE``.
     See :ref:`Configuration Variables`.

   The Scarthgap branches of the repositories receive no further updates after this release.
   If you are on the 0.n.n line, move to Wrynose.

.. rubric:: Features

* ``qemuarm64`` has been added as a reference machine, with the ``extra_fragments/qemuarm64.yml`` kas fragment.
  ``qemux86-64`` remains the default reference machine, and ``qemuarm64`` complements it.
  ``qemuarm64`` will most likely become the default reference machine in a future release.

.. rubric:: Features in 1.2.0 (Wrynose) Only

* dm-verity now protects the read-only root file system from offline tampering, by making the kernel refuse root file system blocks that have been modified on the storage.
  It uses the ``dm-verity-img`` class and the ``dmverity`` initramfs module of ``meta-security``, so if you have used them before, the setup should be familiar.
  It is enabled with ``SULKA_ENABLE_DM_VERITY``, by default whenever the read-only root file system is enabled.
  The Raspberry Pi reference and its Rugix firmware update enable it too.
  See :ref:`dm-verity`.
* A minimal, hardened initramfs, ``sulka-image-initramfs``, has been added to set up dm-verity.
  It is based on ``initramfs-framework``, and it is built only when a feature needs it.
  See :ref:`Initramfs`.
* Verified boot of signed FIT images is available, and enabled on the ``qemuarm64`` reference.
  U-Boot boots only a FIT image signed with your key, which protects the kernel, the device tree and the initramfs, and with it the root hash dm-verity checks the root file system against.
  It also allows testing the U-Boot hardening more completely.
  Verified boot is disabled by default, as each machine needs its own integration, and the root of trust that verifies U-Boot itself is not provided.
  See :ref:`Verified Boot`.
* The CVE databases of the SBOM CVE check can now be pinned to fixed revisions for reproducible reports.
  See :ref:`CVE Check`.

.. rubric:: Bug Fixes

* Several recipe changes of ``meta-sulka-distro`` that applied even without the Sulka hardening now apply only when it is in use.
* Generating new kernel module signing keys at the same path now rebuilds the kernel modules.
  Previously the modules could come from the shared state cache signed with the old key, and the kernel refused to load them (Wrynose only).
* Rebuilding an unchanged image no longer fails in the SBOM CVE check when only the CVE databases have changed since the previous build (Wrynose only).
* Fixed a typo in the U-Boot hardening configuration, which meant that it did not disable ``CONFIG_CMD_ABOOTIMG``.
* Fixed a kernel configuration warning about ``CONFIG_DRM_KMS_HELPER``.

.. rubric:: Maintenance

* All the dependency layers, such as ``openembedded-core`` and ``meta-openembedded``, have been updated.

.. rubric:: Other

* :ref:`Integration Layers` now describes how to apply the kernel hardening to a kernel recipe of your own.

2026.09 (1.1.0 / 0.7.0)
***********************

.. important::

   Two changes in this release need action when you update:

   * Kernel module signing is now enforced by default, and the build fails until you provide the signing keys.
     See :ref:`Module Signing`.
   * ``SULKA_HARDEN_FSTAB`` has been renamed to ``SULKA_HARDEN_MOUNTS``.
     If you set the old variable in your configuration, rename it.

   The next release, due by the end of 2026, is the last one to support Scarthgap.
   If you are on the 0.n.n line, now is a good time to move to Wrynose.

.. rubric:: Features

* The distro configuration and the bbappends have been refactored so that the meta-layers can be used as generic hardening layers, by including a single configuration file in your own distro configuration.
  See :ref:`Using the Hardening Without the Sulka Distro`.
* Kernel module signing is now enforced by default.
  The documentation walks through generating the keys, see :ref:`Building Sulka` and :ref:`Module Signing`.
* A new option, ``SULKA_DISABLE_KERNEL_MODULES``, builds a kernel without loadable module support.
  It is not enabled by default, except when ``SULKA_EXTRA_COMPLIANCY`` is enabled.
  See :ref:`Disabling Kernel Modules`.
* The ``meta-selinux`` dependency is now genuinely optional, and only required when SELinux is the selected mandatory access control module.
* ``/tmp`` is now mounted with ``noexec``, ``nodev`` and ``nosuid`` on systemd systems as well, as it already was on sysvinit systems.
  As the option now covers more than the ``fstab``, ``SULKA_HARDEN_FSTAB`` has been renamed to ``SULKA_HARDEN_MOUNTS``.
  A test checking the mount options has been added.
  See :ref:`Cannot Execute A Script From /tmp, /run Or /var` if this affects your software.
* ``auditd`` is now part of the core packages that are always installed.

.. rubric:: Bug Fixes

* Fixed build warnings about an incorrect ``S`` variable in two recipes.
  The warnings had no effect beyond the message itself.
  A test that catches build warnings has been added so they do not return unnoticed.

.. rubric:: Maintenance

* All the dependency layers, such as ``openembedded-core`` and ``meta-openembedded``, have been updated.

.. rubric:: Other

* The documentation and the READMEs have been revamped.
  Two new pages have been added: :ref:`Building With Sulka` and :ref:`Troubleshooting`.
