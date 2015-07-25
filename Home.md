# Welcome to the diamond wiki!
The diamond library offers a Pythonic way to query your database.

`admins = diamond.select(User).where(c(User.name.equals("the_admin") & User.id.equals(1)) | User.rank.greaterthan(2)).execute() `

Diamond makes smart use of the `&` and `|` operators, allowing you to write complex queries without touching SQL ever again!

## Sections

