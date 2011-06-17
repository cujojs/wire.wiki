Each component in a [[wire spec|wire specs]] will have a well-defined lifecycle that is managed by wire.js.  When wire.js process the spec to create a [[context|contexts]], the components in the spec will go through the following lifecycle stages:

1. Create
1. Configure
1. Initialize
1. Ready

During the Create stage, a [[factory|factories]] creates the component instance.  Then, during each lifecycle stage (including Create), various [[facets]] will be applied to the instance.

Additionally, when a context is destroyed by calling its `destroy()` method, the components will go through a final stage.

1. Destroy

During the Destroy phase, [[facets]] can also be applied, although typically these will be specialized facets that help clean up the component and its resources.