Real Life Examples
A Landing Page for a Product (e.g.: mfy.im)
CRA – Dead simple to create one. But lacks SEO because in order to ‘view the site’, JS files must be executed

Next.js – Good for SEO, since everything is generated from the server. Since content is static you can take advantage of static export

Gatsby – Static content, so perfect of Gatsby. Also, could take advantages of plugins like AMP, PWA, inline critical CSS etc

What I’ll choose: Gatsby seems to be a winner here. However, CRA can do the same stuff with pre-rendering. Read my post: Prerender React App for SEO without SSR or Next.js. If you got enough time I would recommend Gatsby. CRA should also work fine

A ToDo app (e.g.: keep.google.com)
Since it’s a ToDo app we don’t need to consider about SEO, because “private todos” can’t indexed by Google

CRA – Todos are fetched in the browser by calling apis. Users will see ‘loading todos…’. Not a great user experience

Next.js – The list can be fetching from the server itself, so without any loading animations todos will be listed upfront

Gatsby – Todos are dynamic, will change any time. You can’t take advantage of Gatsby here because generating HTML files with todos on the build time is not a good idea. However, it’s possible to create dynamic websites with Gatsby, just like CRA

What I’ll choose – Next.js, since I can take the advantage of SSR here

A Blog (e.g.: coffeencoding.com)
Considering a place where I can manage my posts, it might be a CMS or markdown files

CRA – SEO definetly lacks. Users should be able to read the posts without any loading animations, fast

Next.js – Much better than CRA since users will be able to read the post right away. Good for SEO

Gatsby – Blog posts are static, they don’t frequently change. If you create a new/edit blog posts, npm run build should generate HTML pages with all the contents. If you’re using CMS, you trigger a webhook to rebuild it in Netlify. Perfect for SEO!

What I’ll choose – Gatsby, a perfect one. But I’m sticking with WordPress for my Blog. Why I choose WordPress instead of Gatsby.