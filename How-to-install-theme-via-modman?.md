Hello there. Let`s rock your project with Magento Bootstrap theme ;)

## Requirements

* [modman (Module Manager)](https://github.com/colinmollenhour/modman#installation)


## Init Magento Bootstrap theme

**Step 1.**

Open your Magento folder in terminal and run `$ modman init` command:
<pre>
$ cd path-to-magento-folder/
$ modman init
</pre>


**Step 2.**

Then clone Magento Bootstrap theme with modman:
<pre>
$ modman clone git@github.com:mavenecommerce/mbootstrap.git
</pre>

By default you will download `master` branch and you need to choose another branch `bootstrap_3.0.0`
<pre>
$ cd .modman/mbootstrap/
$ git checkout bootstrap_3.0.0
</pre>

So now you need repair links. Back to Magento folder and run in terminal:
<pre>
$ modman repair
$ modman clean
</pre>


**Step 3.**

Login to Magento admin panel with your browser and check **Allow Symlinks > Yes**

<pre>Admin panel -> System -> Configuration -> Advanced -> Developer</pre>

Open **Template Settings** tab and make changes.

Save changes.


**Step 4.**

Apply Magento Bootstrap theme. Go to:

<pre>Admin panel -> System -> Configuration -> General -> Design</pre>

Open **Package** and **Themes** tab and make next changes:

1. On Package tab find **Current Package Name** field and write **mbootstrap**
2. On Themes tab find **Default** field and write **default**

Save changes and refresh your front-end.

Now you have see default Magento Bootstrap theme without any additional graphic :)