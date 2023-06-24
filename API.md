Mateu central point is its API. This API supports the UI paradigm implemented in Mateu which, basically, says that every user interaction is part of a journey.

So, the user can create journeys by clicking on menu options. He/she is presented the next step in that journey and he/she can ask to run actions from any step.

## The model

The main model element is the Step. It contains the information needed for building the UI for any step.

- Step
  - data
  - rules: Rule[]
  - view: View

The view contains the main skeleton for the UI:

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
