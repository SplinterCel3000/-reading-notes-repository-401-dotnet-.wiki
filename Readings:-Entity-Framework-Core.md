**Entity Framework Core**

- Entity Framework (EF) Core is a lightweight, extensible, open source and cross-platform version of the popular Entity Framework data access technology.


**The Model**

- With EF Core, data access is performed using a model.

- A model is made up of entity classes and a context object that represents a session with the database, allowing you to query and save data.

- How to make them. 
  - You can generate a model from an existing database
  - hand code a model to match your database
  - use EF Migrations to create a database from your model, and then evolve it as your model changes over time


**EXAMPLE**

using Microsoft.EntityFrameworkCore;
using System.Collections.Generic;

`namespace Intro`
`{`
    `public class BloggingContext : DbContext`
    `{`
        `public DbSet<Blog> Blogs { get; set; }`
        `public DbSet<Post> Posts { get; set; }`

        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            optionsBuilder.UseSqlServer(
                @"Server=(localdb)\mssqllocaldb;Database=Blogging;Integrated Security=True");
        }
    }

    public class Blog
    {
        public int BlogId { get; set; }
        public string Url { get; set; }
        public int Rating { get; set; }
        public List<Post> Posts { get; set; }
    }

    public class Post
    {
        public int PostId { get; set; }
        public string Title { get; set; }
        public string Content { get; set; }

        public int BlogId { get; set; }
        public Blog Blog { get; set; }
    }
}

---


**Querying**

- Instances of your entity classes are retrieved from the database using Language Integrated Query (LINQ)

`using (var db = new BloggingContext())`
`{`
    `var blogs = db.Blogs`
        `.Where(b => b.Rating > 3)`
        `.OrderBy(b => b.Url)`
        `.ToList();`
`}`


---

**Saving Data**

- Data is created, deleted, and modified in the database using instances of your entity classes.

`using (var db = new BloggingContext())`
`{`
    `var blog = new Blog { Url = "http://sample.com" };`
    `db.Blogs.Add(blog);`
    `db.SaveChanges();`
`}`

---
