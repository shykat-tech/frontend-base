# Flow

---

1. As always our app starts from `app.vue` file.
2. Then it goes to `layouts/default.vue` where we can define our default layout.
3. Then it goes to `pages/[...slug].vue` where we can define our main page -- which handles all the dynamic routes and fetches the data for the page.
4. In our `pages/[...slug].vue` we will fetch the data for the page with dynamic <b>pageUrl</b> and then render the component based on the page type -- for example, if the page type is `page.HomePage` we will render the `HomePage.vue` component which is located in `components/pages/HomePage.vue`.
5. In the `HomePage.vue` we will receive the page data as a prop and then render the page based on the body content -- for example, if the body content type is `hero` we will render the `Hero.vue` component which is located in `components/blocks/Hero.vue`.
6. So now when the route changes, the `pages/[...slug].vue` will fetch the data for the page and then render the component based on the page type and body content type, and then that component will dynamically show the block based on the block type and block value.
7. For a new page, we just need to create the `components/pages/[page-name].vue` component -- matching with the type name that comes from our API. Then we can create as many block components as we want in that page, and then we can just add the block in the `componentLookup` object as a key-value pair -- where the key is the block type and the value is the component name `[block_type]: ["block_component_name"]`. Then we can use that block in our page body content and it will automatically render the block component based on the block type.

> We mapped the components lookup in the `nuxt.config.ts`. There we defined the `components` directory.
