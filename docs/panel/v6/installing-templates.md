# Installing Templates

Convoy builds every server from an image: an operating system's disks plus the hardware settings it needs. You install
images from inside the panel, from Convoy's catalogue of ready-made builds, so there's nothing to download or build on
your nodes.

The catalogue has AlmaLinux, Debian, Rocky Linux, Ubuntu, and Windows Server. The Windows Server images are evaluation
editions, so activate servers built from them with your own licenses.

## Installing Images from the Catalogue

Open **Admin → Images** and choose **Browse catalogue**:

![The Images page in the admin area, with the Browse catalogue button](/assets/images/v6-images-browse-catalogue.png)

Choose **Import** next to each image you want to offer:

![The image catalogue, listing each operating system with an Import button](/assets/images/v6-image-catalogue.png)

Imported images show up on the Images page straight away, ready to pick when a server is created or rebuilt.

## Letting Nodes Download Images

A node downloads an image the first time a server is built from it there. Proxmox does the download and checks it, so a
Windows image, at around 10 GB, makes that first build slower. Later builds on the same node reuse the download.

Proxmox needs a storage on the node that accepts disk images. It's off by default, so turn it on for one storage, such
as `local`: in Proxmox, open **Datacenter → Storage**, edit the storage, and add **Import** to its **Content**. Until
you do, builds on that node fail with "No storage on <node> accepts disk images".

## Updating Images

When the catalogue has a newer build of an image you've imported, it shows **Update** instead of **Import**. Updating
adds the new build as a new version. New servers and rebuilds get the newest version, and existing servers keep running
what they were built from.
