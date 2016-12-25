### Description
Use this shortcode, if you want to show an interactive list of publications with filters and a tag cloud in a post or page.

### Parameters
**user (optional)**
> (integer) The IDs of the authors their publications you want to show (separated by comma).

**type (optional)**
> (integer) The publication types for publications you want to show (separated by comma).

**author (optional)**
> (string)  If you want to display only publications of one or more authors, so set here the IDs of the authors (separated by comma).

**exclude (optional)**
> (integer) One or more IDs of publications (separate by comma) you don’t want to show.

**order (optional)**
> (string) The order clause for publications. Default is date DESC. Possible values: bibtex, title, type, year.

```
Examples:
[tpcloud order="title ASC"]
[tpcloud order="type ASC, title ASC"]
```