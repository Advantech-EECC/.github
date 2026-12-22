# Advantech ETC

Advantech is a global leader in industrial computing and IoT solutions. The BSPs developed by the Advantech Engineering and Technology Center offer distinct advantages for developers working with Yocto, particularly in industrial IoT environments, by providing optimized, reliable, and hardware-specific support for embedded systems.

## Modular BSP

A Modular BSP is a lightweight board support package tailored for Yocto-based IoT applications. It provides a streamlined set of components—including the kernel, bootloader, and a minimal root filesystem—required to boot and run an IoT device. By minimizing build complexity and system overhead, it enables faster development cycles, smaller image sizes, and improved performance. This makes it especially suitable for resource-constrained edge devices and rapid prototyping in industrial environments.

### Supported Hardware

#### NXP
* [AOM-5521 A1](https://www.advantech.com/en-eu/products/77b59009-31a9-4751-bee1-45827a844421/aom-5521/mod_75b36e99-ac3f-4801-8b2b-1706ade1025d) (`aom5521a1-db2510` NXP i.MX 95)
* [AOM-5521 A2](https://www.advantech.com/en-eu/products/77b59009-31a9-4751-bee1-45827a844421/aom-5521/mod_75b36e99-ac3f-4801-8b2b-1706ade1025d) (`aom5521a2-db2510` NXP i.MX 95)
* [ROM-2820](https://www.advantech.com/en-eu/products/8fc6f753-ca1d-49f9-8676-10d53129570f/rom-2820/mod_bb82922e-d3a2-49d7-80ff-dc57f400185e) (`rom2820-ed93` NXP i.MX 93)
* [ROM-2620](https://www.advantech.com/en-eu/products/8fc6f753-ca1d-49f9-8676-10d53129570f/rom-2620/mod_294031c8-4a21-4b95-adf2-923c412ef761) (`rom2620-ed91` NXP i.MX 8ULP)
* [ROM-5721](https://www.advantech.com/en-eu/products/77b59009-31a9-4751-bee1-45827a844421/rom-5721/mod_271dbc68-878b-486d-85cf-30cc9f1f8f16) (`rom5721-db5901` NXP i.MX 8M Mini)
* [ECU-150 A1](https://www.advantech.com/en-us/products/7332cf9e-bf70-4a79-b0b6-fd8a2182cd72/ecu-150/mod_7af3b0b8-4e52-4ed2-bbdc-22ad3222def0) (`ecu150a1` NXP i.MX 8M)
* [ROM-5722](https://www.advantech.com/en-eu/products/77b59009-31a9-4751-bee1-45827a844421/rom-5722/mod_11aa0c77-868e-4014-8151-ac7a7a1c5c1b) (`rom5722-db2510` NXP i.MX 8M Plus)
* [ROM-5720](https://www.advantech.com/en-eu/products/77b59009-31a9-4751-bee1-45827a844421/rom-5720/mod_4fbfe9fa-f5b2-4ba8-940e-e47585ad0fef) (`rom5720-db5901` NXP i.MX 8M)
* [ROM-5620](https://www.advantech.com/en-eu/products/77b59009-31a9-4751-bee1-45827a844421/rom-5620/mod_af8aa75b-54fb-4890-8ea6-a927fe0ea2e1) (`rom5620-db5901` NXP i.MX 8X)
* [RSB-3720](https://www.advantech.com/en-eu/products/5912096e-f242-4b17-993a-1acdcaada6f6/rsb-3720/mod_d2f1b0bc-650b-449a-8ef7-b65ce4f69949) (`rsb3720` NXP i.MX 8M Plus)

#### Rockchip

* [RSB-4810](https://www.advantech.com/en-eu/products/b6edc1fb-ade2-4760-986c-451b7b3d6dd5/rsb-4810/mod_244fc43f-9c10-43c8-bf08-79cda2e5a8bd) (`rsb4810` Rockchip RK3568, preliminary)
* [AOM-5841](https://www.advantech.com/en-eu/products/77b59009-31a9-4751-bee1-45827a844421/aom-5841/mod_d6f66cbb-526d-46ed-887f-25a3c0aacc3a) (`aom5841-db2510` Rockchip RK3576, preliminary)

#### Qualcomm

* [AOM-2721](https://www.advantech.com/en/resources/news/advantech-unveils-aom-2721-a-size-l-open-standard-module-osm-featuring-qualcomm-qcs6490-for-on-device-ai-scenarios) (`aom2721-qcs6490-ed92` Qualcomm QCS6490, preliminary)
* [AOM-5721](https://www.advantech.com/en-eu/resources/news/unleashing-qualcomm-qcs6490-aom5721) (`aom5721-qcs6490-db6700` Qualcomm QCS6490, preliminary)

#### Texas Instruments

* [ECU-1270](https://www.advantech.com/en-us/products/74040144-3f21-4a2c-b01e-dcadd0778058/ecu-1270/mod_5c264c06-99dc-4094-a74b-1f0ea881d960) (`ecu1270-2g` TI AM6734, preliminary)

### Repositories

* [bsp-registry](https://github.com/Advantech-EECC/bsp-registry): Advantech BSP configurations registry.
* [bsp-registry-tools](https://github.com/Advantech-EECC/bsp-registry-tools): Advantech BSP Registry tooling.
* [imx-manifest](https://github.com/Advantech-EECC/imx-manifest): Helps coordinate multiple layers and components in i.MX Yocto builds.
* [qcom-manifest](https://github.com/Advantech-EECC/qcom-manifest): Repo manifests with pinned versions for Qualcomm Modular BSP builds.
* [meta-modular-bsp-nxp](https://github.com/Advantech-EECC/meta-modular-bsp-nxp): Yocto meta-layer for NXP-based Advantech platforms. Supports building custom Linux distributions for embedded devices.
* [meta-modular-bsp-rockchip](https://github.com/Advantech-EECC/meta-modular-bsp-rockchip): Yocto meta-layer for Rockchip-based Advantech platforms, built on upstream meta-rockchip.
* [meta-modular-bsp-qcom](https://github.com/Advantech-EECC/meta-modular-bsp-qcom): Yocto meta-layer for Qualcomm-based Advantech platforms, built on Qualcomm Linux.
* [meta-modular-bsp-ti](https://github.com/Advantech-EECC/meta-modular-bsp-ti): Yocto meta-layer for Texas Instruments-based Advantech platforms, built on the TI Processor SDK.
* [meta-modular-bsp-extra](https://github.com/Advantech-EECC/meta-modular-bsp-extra): Yocto layers for secure boot and root filesystem encryption, currently for NXP i.MX 8/9.
* [modular-bsp-test-definitions](https://github.com/Advantech-EECC/modular-bsp-test-definitions): LAVA test definitions for validating BSPs on hardware.
* [modular-bsp-handbook](https://github.com/Advantech-EECC/modular-bsp-handbook): Modular BSP knowledge base ([read online](https://advantech-eecc.github.io/modular-bsp-handbook/)).
* [linux-imx](https://github.com/Advantech-EECC/linux-imx): Fork of the i.MX Linux kernel source. Tailored for Advantech's ARM-based platforms.

## Contributing

Contributions are welcome! Each request will be reviewed on a per-project basis, so the best place to begin is the repository of the project you’re interested in contributing to.
