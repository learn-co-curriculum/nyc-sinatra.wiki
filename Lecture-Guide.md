## NYC Sinatra Lecture - Nested Forms

Read the readme and get a high-level sense of what the app is supposed to do. Since this lab has virtually no tests written, it's important to have a really good idea of the features you're expected to build. Running shotgun and trying everything out in the browser at every step is a really good idea for this lab, and helps us build something that would actually be usable.

### Overview: 
The following functionality should be set up in your migrations and models:

* Landmarks (e.g. Ed Koch Queensboro Bridge), figures (e.g. Ed Koch), and titles (e.g. Mayor) are the resources we'll be working with.
* Relationships are as follows:
	* A landmark `belongs_to` a figure, figure `has_many` landmarks
	* A figure `has_many` titles and a title `has_many` figures.

The forms in our app should be complex, meaning they will have nested fields: for example, you can create a title and select any figures who may have that title all in the same form. This should be the central focus of the lecture, along with reviewing ActiveRecord relations.

### The Schema

Given the resources and relationships outlined in the overview, we need some foreign keys and a join table to make our associations work properly.

Go through each model starting with `Landmark` and going in logical order from there.

Since the focus of this lab is nested forms, we can have the models and migrations already built out, but take the time to go through and review what's going on in these files.

#### Question: How do we create a `belongs_to` relationship? Where does the foreign key go?

#### Question: How do we create a many to many relationship? We need a join table (`figure_titles`).

***Go over how join tables work. Review the "has many through" relationship.***

### Basic Routes & Views

Build separate controllers for each resource and check for understanding of basic routing. Each resource should have a route and an action at least for `#index` and `#show`.

### Forms

Since the focus of this lecture is forms, we should build out the `#new` and `#create` actions for at least landmarks and titles.

#### NESTING: The form to create landmarks should allow users to select the figure that the landmark `belongs_to`, the form to create titles should allow users to select multiple figures who have that title.

As you're building the forms, keep on emphasizing the name attribute and how to properly structure params so we can do mass assignment. Inspect the page to look at the forms, connect the form to what we see in params.
