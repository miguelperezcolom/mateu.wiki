> **IMPORTANT NOTE: To be rewritten**

Mateu central point is its [simple API](https://demo.mateu.io/webjars/swagger-ui/index.html). This API supports the UI paradigm implemented in Mateu which, basically, says that every user interaction is part of a journey.

<p align="center"><img src="images/mateu-java-flow-0-17.png?raw=true" width="500"/></p>

So, the user can create journeys by clicking on menu options. He/she is presented the next step in that journey and he/she can ask to run actions from any step.

At some point, I will provide additional endpoints to bundle some calls, for efficiency reasons. E.g. running one action always implies recovering the updated status of a journey and the current step, so we can bundle them together in 1 only network roundtrip.

Please notice that the api only understands one level (journey / step / actions), so nested components must be handled by the implementor using the action ids or whatever.

## The model

The main model element is the Step. It contains the information needed for building the UI for any step and includes data, rules and the view definition.

- Step
  - data
  - rules: Rule[]
  - view: View

Please notice that data and rules are common for all the components inside a view, so you need to add prefixes or whatever in order to avoid conflicts. The same happens for action ids: the action is performed for the whole step, so actions for different components need to be prefixed to avoid conflicts.

The view contains the main skeleton for the UI, similarly to any html page:

- View
  - title
  - subtitle
  - header
    - components: Component[]
  - left
    - components: Component[]
  - main
    - components: Component[]
  - right
    - components: Component[]
  - footer
    - components: Component[]

The components inside every view slot are rendered one below the other, and they contain the following things:

- Component
  - id
  - metadata: ViewMetadata
  - attributes: Map<String, Object>

The ViewMetadata can be of different types:

- Form <-- remove?
- Crud
- Card
- Stepper
- Tabs
- Accordion
- Action bar
- Section

Inside a form we can find the following things:

- title
- subtitle
- status
- readOnly
- badges
- sections
- actions
- mainActions
- validations

Inside each section we can find:

- id
- caption
- description
- type: one of Card, Transparent, Tab, Accordion
- readOnly
- actions
- fieldGroups

For each field group we have:

- id
- caption
- lines

For each line we have:

- fields

For each field we have:

- id
- type
- stereotype
- observed
- caption
- placeholder
- cssClasses
- description
- validations
- attributes
