Explicit Joins

from Book book join book.publisher publisher
where publisher.name = 'PWN'

from Book book join book.chapters chapter
where chapter.title = 'Hibernate performance'

Implicit Joins

from Book book where book.publisher.name = 'Packt'

String q = "from Book book where book.chapters.title = 'Many2many'";
Query query = session.createQuery(q);
List<Chapter> chptrs = query.list();

Outer Joins

from Book book left join book.publisher

Fetching Associations

from Book book join fetch book.publisher publisher