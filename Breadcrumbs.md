Breadcrumbs help to expose the hierarchy, not the particular clicks of a user. Its logic is more clear and most of it is only in one Mixin, not scattered throughout the code.

##### Table of Contents  
* [Design](#design)
  * [Explorer screens](#explorer-screens)
  * [Non-explorer screens](#non-explorer-screens)
* [Usage](#usage)

### [Design](https://www.patternfly.org/pattern-library/navigation/breadcrumbs/)
- this design follows [Patternfly guidelines](https://www.patternfly.org/pattern-library/navigation/breadcrumbs/)
- First, show the path from the navigation (E.g.: Compute > Infrastructure > Providers)
- Only breadcrumbs which lead somewhere should be clickable (last breadcrumb in the menu, etc.)
- The end of the breadcrumb string should represent the page a user is currently viewing
- When using breadcrumbs, be sure to include them on every page throughout the application.
  - Exception: when content is shown on in a separate window without navigation (ex. reports), breadcrumbs are not required


![Screenshot from 2019-05-13 10-30-22](https://user-images.githubusercontent.com/32869456/57608802-f1324780-756d-11e9-83cf-2fd12360358c.png)

##### Explorer screens

- Show the tree path in the breadcrumbs includes accordion header

**Default**

![Screenshot from 2019-05-13 10-30-38](https://user-images.githubusercontent.com/32869456/57608816-fa231900-756d-11e9-8b2c-fd4949dad6d5.png)

**Detail**

![Screenshot from 2019-05-13 11-01-49](https://user-images.githubusercontent.com/32869456/57609122-8d5c4e80-756e-11e9-8916-9d0c9d6ae3e0.png)

**Detail action**

![Screenshot from 2019-05-13 10-31-16](https://user-images.githubusercontent.com/32869456/57608828-014a2700-756e-11e9-8166-8138cb4bb531.png)

**Action**

![Screenshot from 2019-05-13 11-02-40](https://user-images.githubusercontent.com/32869456/57609192-ac5ae080-756e-11e9-89a4-9da38e9daae7.png)


**Tagging/Ownership/etc.**
- Show the item breadcrumb only when there is only one item

One item

![Screenshot from 2019-05-13 11-04-37](https://user-images.githubusercontent.com/32869456/57609450-3440ea80-756f-11e9-80fb-aade39dc498b.png)


More items

![Screenshot from 2019-05-13 11-05-41](https://user-images.githubusercontent.com/32869456/57609454-386d0800-756f-11e9-9e7f-18e89022712c.png)



**Ancestry**

![image](https://user-images.githubusercontent.com/32869456/56895268-e6b18180-6a88-11e9-8d7b-12ffbb3f889d.png)

- only Services. Services are missing hiearchy in the tree (because of performance). 

**Filters**

- are not a part of the hiearchy

![Screenshot from 2019-05-13 11-05-56](https://user-images.githubusercontent.com/32869456/57609432-2b501900-756f-11e9-8d01-f88a0d0dc3ec.png)


##### Non-explorer screens

**Default**

![Screenshot from 2019-05-13 10-32-02](https://user-images.githubusercontent.com/32869456/57608877-2048b900-756e-11e9-970c-e2909e059098.png)

- There could be different header on the landing page, should be included in the menu part (however two controllers are using dynamic headers: hosts, clusters.)

**Detail**

![Screenshot from 2019-05-13 10-32-19](https://user-images.githubusercontent.com/32869456/57608916-2c347b00-756e-11e9-9beb-36430a259cba.png)

- Instead of the header show item breadcrumb

When wrong
`...Menu Breadcrumbs` > **`Item`** > _`Header`_
Compute > Infrastructure > Providers > **HyperV** > _HyperV (Summary)_

When right
`...Menu Breadcrumbs` > **`Item`** 
Compute > Infrastructure > Providers > **HyperV**

_Why not use a header instead of a item?_
This is because of nesting. The header part is lost when a user clicks on some action and so the breadcrumbs would change from:

`Compute > Infrastructure > Providers > Infrastructure Providers > HyperV (Summary)`

to:

`Compute > Infrastructure > Providers > Infrastructure Providers > HyperV > Edit Infrastructure Providers 'HyperV'`
 
**Detail Action/Action**

![Screenshot from 2019-05-13 10-32-28](https://user-images.githubusercontent.com/32869456/57608937-39516a00-756e-11e9-80b6-d7648e85e7e4.png)

**Tagging/Ownership/etc.**
- Show item breadcrumb only when there is only one item

One item
![Screenshot from 2019-05-13 10-32-42](https://user-images.githubusercontent.com/32869456/57608973-4706ef80-756e-11e9-9d31-167b04afce13.png)

More items
![Screenshot from 2019-05-13 10-36-01](https://user-images.githubusercontent.com/32869456/57609007-51c18480-756e-11e9-88f4-6e55698e7fb4.png)



### Usage

A controller should include Breadcrumbs mixins:

`include Mixins::BreadcrumbMixin`

and then it has to define a new method:

`def breadcrumbs_options`

- which returns a hash with variables depended on the controller and its type:
```ruby
{
:breadcrumbs    => ..., 
:include_record => ..., 
:record_info    => ...,
:record_title   => ...,
}
```

All controllers should contain:

```ruby
{
:breadcrumbs => [
  { :title => ... , :url => ?, :key => ? }
  ]
}
```

- which sets a way in the main navigation menu:

- `:title`  - title of the breadcrumb, eg. `_('Cloud Providers)'`
- `:url` - url, eg. `controller_url`

A breadcrumb can have also:
- `:key` - using in tree views, key for the item, eg. `root`
- `:action` - additional action for using with the key, eg. `accordion_select`

#### Variables

All variables are optional.

`:record_info => @ems`

- some controllers use different variables to store information about a current item. Most of them are using `@record`, which is a default variable. If not, then you have to manually set which variable is used.

`:record_title    => :key`

- Method which stores a title of the variable set in the record_info ( `:title = @ems.key` )

**Explorer controllers**

`:include_record => true`

- when the title of the shown item is missing, e.g. in edit actions. Mostly used when trees do not contain all nodes.

**Schema of breadcrumbs flow**

![Untitled Diagram](https://user-images.githubusercontent.com/32869456/55399118-87745600-554a-11e9-855c-2e50192818ab.png)