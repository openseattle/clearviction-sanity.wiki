## Calculator page naming convention

**< marker > - < section-name > - < branch-name > - < page-number > - < outcome >**

ex: **"m-offense-fish-1-cont"** -> in the misdemeanor calculator, in the offense section, the first page of the fishing violation questions, and the page is not an end page, so we continue.

1. **marker** - options are either `m` for misdemeanor, or `f` for felony. This is used to determine which calculator the page belongs to.

2. **section-name** - the section of the calculator that the page belongs to. The section name should correspond to the name of the section of the calculator the page is in. Options are:

- head: the initial section of the calculator
- offense: general questions about the offense
- circ: surrounding circumstances
- terms: terms of the offense

3. **branch-name** - a one word branch-name of the page, or part of the section to further refine the page. Examples are:

- fish: the pages about fishing violations
- pro: the pages about prostitution
- dv: the pages about domestic violence
- main: if it is a general section, or you don't need to specify any further

4. **page-number** - the order of the page in the section. This is used to determine the order of the pages in the navigation. The first page in a section should be 1, and the next page should be 2, and so on. Pages with a **outcome** that are NOT _continue_, will branch off and retain the parent **page-number** of the page it came from.

5. **outcome** - denotes the outcome of the page. Options are:

- cont: the page is not an end page, and the user should be able to continue to the next page, via any number of choices.
- eligible: the page is an end page, and the user's conviction is eligible for vacating.
- ineligible: the page is an end page, and the user's conviction is ineligible for vacating.
- undetermined: the page is an end page, and the user's conviction is undetermined at this time. When we have further product covering felonies this will change.

### Example

<img src="https://res.cloudinary.com/eleni/image/upload/v1679431862/naming-convention-example_cmoyqi.png" width="900" />