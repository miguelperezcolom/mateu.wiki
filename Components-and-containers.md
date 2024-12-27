Inside a Mateu UI you can place Views which, basically, layout the components in header, left aside, main, right aside and footer parts. Inside those parts you can place components or layout containers.

These are the currently supported components:

- Forms
- Cruds
- Result pages
- Cards
- Html elements / web components
- Layouts

UIs built with Mateu are made of 2 basic elements: components and containers. We use containers to layout a set of components.

If you display a simple component (e.g. because you returned it as the result from a call to a menu action) that component will be wrapped inside a vertical layout inside a view, even though that happens transparently for you.

So, the structure in the  browser will always be:

- UI
  - View
    - Layout
      - Components
