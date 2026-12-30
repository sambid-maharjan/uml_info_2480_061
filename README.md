# Bookstore catalog and inventory editor

**UMass Lowell · INFO 2480 · Spring 2024**  
ColdFusion Markup Language (CFML) · SQL · Bootstrap

A bookstore may stock several editions of the same title. This course project uses ISBN-13 to identify the edition a catalog editor wants to change. The editor combines a publisher lookup, a book form and an optional cover image upload.

I [split the storefront into reusable templates](https://github.com/sambid-maharjan/uml_info_2480_061/commit/15c6cb601b1bf5ac3ddb8d3e4cf4b21b443625a5) and [added the catalog editor, book detail page and cover upload code](https://github.com/sambid-maharjan/uml_info_2480_061/commit/fa26be8bf9f1d5dcfba80b37e2aca4512e2c723b). Dan Card contributed the [starter site](https://github.com/sambid-maharjan/uml_info_2480_061/commit/ceaa44bbce8332cb09fe57ecead7b4eb27903a70) and [search form changes](https://github.com/sambid-maharjan/uml_info_2480_061/commit/7e332cd08f59f59992429e275805d4df5db082a2).

## Follow an edit through the code

| Step | What the code does |
| --- | --- |
| [Find a book](./Management/addedit.cfc#L52-L81) | Filters the editor’s list by title, loads a specific edition by ISBN-13 and retrieves the publishers for the dropdown. |
| [Render the editor](./Management/addedit.cfm#L33-L65) | Maps the selected row into form fields. The CFML template handles the page layout and sends submitted values to a ColdFusion component. |
| [Save the record](./Management/addedit.cfc#L8-L44) | Binds typed SQL parameters, then inserts a new ISBN-13 or updates the matching row. A blank description becomes SQL `NULL`. |
| [Store the cover](./Management/addedit.cfc#L46-L50) | Writes the optional image to disk and returns the server-assigned filename for the database record. |

The storefront uses a [separate search query](./bookstore.cfc#L5-L15) that matches part of a title or ISBN-13 and joins the publisher’s name to each result.

## Local review

This is a coursework snapshot. The repository does not include a database creation script, sample records or automated tests. These are prerequisites for a local reconstruction. A clean installation has not been verified.

1. Use a local CFML runtime with support for `Query` and `fileUpload`. Match the filename casing of the component and template references on case-sensitive systems.
2. Configure a local datasource for a database that supports the SQL Server-style conditional statements in the save query. Update the datasource references in `Management/addedit.cfc` and `bookstore.cfc` to match. Keep credentials outside the repository.
3. Create a `publishers` table with `publisherID` and `name`, and a `books` table with the [columns in the insert statement](./Management/addedit.cfc#L19-L29). Link `books.publisher` to `publishers.publisherID`. Seed one fictional publisher and two editions with different ISBN-13 values.
4. Replace the machine-specific image path with an isolated, writable directory. Keep the app local and use synthetic data only.

**Suggested check.** Load one edition by ISBN-13, change its title and save. Confirm the original row changed, its sibling edition stayed intact and the row count stayed the same. Then submit a new ISBN-13 and check for one additional row.

## Next steps

- Initialize new-book fields and load the genre list. Preserve the existing cover when an edit does not include a new upload.
- Complete the [results page](./details.cfm) and test searches returning zero, one and several books.
- Add a reproducible local schema and sample records. Before deployment, review access controls, upload validation and debugging output.

[MIT license](./LICENSE) · Copyright © 2024 daniel-card
