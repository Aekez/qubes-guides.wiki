As a new Qubes user, it can at times be tricky to know how to remove VM's in Qubes, in particular because there are special approaches to the different kinds of VM's.


## Being aware of the important differences when and how you're removing VM's
Please remember that the removal method matters. If you don't know what this means, then please this entire page carefully.

### Removal by the qvm-remove command
All AppVM's are removed with qvm-remove, these are not installed by an RPM package, and are instead products made from an existing RPM package VM, such as your default out-of-the-box templates. These "products", such as AppVM's or cloned templates, are removed with qvm-remove, but qvm-remove will not remove the RPM package VM's installed through dnf. For default RPM installed package removal, look below for 'dnf remove' method. In regard to qvm-remove, you must always remember to only use it to remove "products" that came from the default dnf installed templates. All AppVM's are such products, and so too are all cloned templates. This can be a bit confusing, as normally templates are the default RPM installed packaged VM's, but any cloned template is as pr. our above listed definition, also a "product". You can remove an RPM package installed VM template without removing it's product clone, and vice versa. 

_Another way looking at it, qvm-remove is a method to remove everyday VM's, while 'dnf remove' is a removal of fundamental system templates, for example when upgrading by downloading a new updated RPM installed template version, and you afterwards need to remove the old._ 

***

### Removal by the 'dnf remove' command
Any template which came pre-installed on Qubes out-of-the-box, or was installed as an RPM package over the internet, will have to be removed with 'dnf remove' and not qvm-remove. For Qubes 4.0, these are fedora-26, debian-9, whonix-gw, whonix-ws. Clones of these are "products" and not actual RPM packages. You can remove an RPM package installed VM template without removing it's product clone, and vice versa. 

_Another way looking at it, qvm-remove is a method to remove everyday VM's, while 'dnf remove' is a removal of fundamental system templates, for example when upgrading by downloading a new updated RPM installed template version, and you afterwards need to remove the old._

***

### Standalone VM's
These are a bit more tricky, as they can both be a product, and they can also be an RPM package install. The kind of Standalone VM's which are installed through RPM packages, follow a similar logic as to the 'dnf remove' logic. But other standalone VM's, which was installed manually, for example through an image- or iso-file, will follow the product removal logic up above. If being new to Linux, this might confuse you a bit, please read again or ask the community if you're in doubt.

***

### Untying templates before removal
Irregardless of which removal method is needed, templates can only be removed if they are no longer serving any function in Qubes. By untying any AppVM's or services to the template, the template is automatically a free "block" which you can then follow up and remove with above steps, for the type of removal accordingly. Using the "qvm-ls" command in your dom0 terminal will give you an overview where all templates are tied down (expand window so you can see the table fully). Go into each AppVM's VM GUI Settings to change the old template to the new template, so that it's no longer tied to the old template you want to remove. Furthermore, check if the old template is listed in the global settings. Type "Qubes-Global-Settings" in your dom0 terminal to get the GUI Window to popup. If the old template is listed, change it to the new template. **IMPORTANT:** While not always an issue, make sure your new template actually "works" before you delete the old one. For example, check if your internet connection still works. Check any important AppVM's, etc. Now that you untied it completely from Qubes, and you made sure the new template serves and functions as it should, you can then proceed to the removal procedure, whichever removal method is required for said template. If you're unsure which method to use, then read the removal method headlines up above, or ask in the Qubes community.

***

### Knowing the difference of removal procedure matters
There may one day arrive an update that does not allow to use qvm-remove on RPM installed packaged VM's, but for now if mixing them up, it can lead to some messy results that can be tricky to troubleshoot. So by all means, don't mix them up. 

***

### Think carefully before you do something you don't know what does
Please think twice before you do any of this by simply following what I'm saying blindly. Knowing what you're doing before doing it, is important. Don't just do it blindly. Try better grasp how these two removal methods are different, so you don't use the wrong method by mistake.