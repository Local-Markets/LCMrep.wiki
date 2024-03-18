# Description relational model

Local Market is a web site where there are communities, the administrators of the web site that have as attributes: id, name, email and password, will be able to add, modify or delete these communities, which will have as attributes: id, name, location, photo, quantity of users and products.

At the same time each community has associated users, users can be buyers or sellers. In general, a user has the following attributes: id, name, password, email, telephone, opinions about products and a shopping cart, where they can add or delete products published in the same or in a different community.

If the user is a seller, he/she will also have associated a sales permission, social networks, location, order list and an associated product gallery where sellers can add, modify or delete a product, this gallery will be the one shown to users who are part of a community, a user can be in one or several communities at the same time.

The products in each community have an id, name, price, photo, description, rating and associated product gallery.

Transactions are not made directly within the site, the site only serves as a communication bridge between the seller and the buyer, usually transactions will be made directly and physically between sellers and buyers.

