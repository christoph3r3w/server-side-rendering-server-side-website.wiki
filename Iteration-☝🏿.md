# design

### Site-map
* **first site map**

![IMG_4940](https://github.com/christoph3r3w/server-side-rendering-server-side-website/assets/144007933/40cc3d10-cc8b-407f-aa97-b09bce31d726)

* **the first general sketch i made for the design of the articles**

![IMG_4937](https://github.com/christoph3r3w/server-side-rendering-server-side-website/assets/144007933/7686cbd0-0d51-440a-a568-056db3691c4a)

### wire-flow mobile

![Screenshot 2024-03-08 124221](https://github.com/christoph3r3w/server-side-rendering-server-side-website/assets/144007933/a23ad867-4ee9-49d6-a87f-741ee7780ef3)


# build

based on the site map I have made the following _routes_

> **route for all the articles**
```js

app.get('/', function (request, response) {
  // Haal alle personen uit de WHOIS API op
  const postsUrl = `${apiUrl}/posts?per_page=27`;
  const usersUrl = `${apiUrl}/users`;
  const categoriesUrl = `${apiUrl}/category`;
  Promise.all([fetchJson(postsUrl), fetchJson(usersUrl), fetchJson(categoriesUrl)])
  .then(([postsData, usersData, categoryData]) => {
      // Render index.ejs and pass the fetched data as 'posts' and 'users' variables
      response.render('index.ejs', { posts: postsData, users: usersData, category: categoryData  });
  })
  .catch((error) => {
    // Handle error if fetching data fails
    console.error('Error fetching data:', error);
    response.status(500).send('Error fetching data');
});
}) 
```
> **route for the individual articles**
```JS
app.get('/posts/:id', function (request, response) {
  // Fetch the post with the given id from the API
  const postId = request.params.id;

  fetchJson(`${apiUrl}/posts/${postId}`)
  .then((apiData) => {
      // Render post.ejs and pass the fetched data as 'post' variable
      response.render('posts.ejs', { post: apiData  });
  })
  .catch((error) => {
      // Handle error if fetching data fails
      console.error('Error fetching data:', error);
      response.status(404).send('Post not found');
  });
});

```

> **route for the author's**
```JS
app.get('/author/:id',function(req,res){
  // the data i need for this page
  const postsUrl = `${apiUrl}/posts?author=${req.params.id}`;
  const usersUrl = `${apiUrl}/users?include=${req.params.id}`;

  Promise.all([fetchJson(postsUrl), fetchJson(usersUrl), fetchJson(`${apiUrl}/author/${usersUrl}`)])
  .then(([postsData, usersData]) => {
      // Render colofon.ejs and pass the fetched data as 'posts' and 'users' variables
      // console.log("user", usersData, "posts", postsData)
      res.render('author.ejs', { posts: postsData, users: usersData[0] });
  })

  // Handle error if fetching data fails
  .catch((error) => {
    console.error('Error fetching data:', error);
    res.status(500).send('Error fetching data');
  });})

```

# integrate

# test