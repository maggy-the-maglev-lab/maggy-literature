# Uploading new theses

When uploading new theses, you want to also include an entry in [README.md](../README.md). You can do this from the GitHub website without installing anything, or on a local copy with git.

## File naming

```
<YEAR>/<YEAR>_<UNIVERSITY>_<TYPE>_<firstname>_<lastname>.pdf
```

| Placeholder | Description |
| --- | --- |
| ``<UNIVERSITY>`` | The university's abbreviation, like ``NTNU``, ``UNIPD``, ``UNIVE`` and so on. |
| ``<TYPE>`` | ``BSc_thesis``, ``MSc_thesis`` or ``project_thesis``. For other material, use a short description like ``bachelor_poster``. |

## README entry

Add the entry at the end of the list under ``### <YEAR>``, and create that heading if it does not exist yet.

```md
<N>. <A. Surname>, "<Title>", <TYPE>, <DEPARTMENT>, <UNIVERSITY>, <CITY>, <YEAR>. [PDF](./<YEAR>/<FILE>.pdf) &middot; [Published](<URL>)
```

| Placeholder | Description |
| --- | --- |
| ``<N>.`` | Number in the list (one larger than the previous entry) |
| ``<A. Surname>`` | To include several authors, write them as ``A. Surname, B. Surname, and C. Surname``. |
| ``<TYPE>`` | ``B.Sc. thesis``, ``M.Sc. thesis`` or ``Project thesis``. |
| ``<DEPARTMENT>`` | Abbreviation, such as ``ITK`` (NTNU) or ``DEI`` (UNIPD). |
| ``<URL>`` | Links to the published version. For example, theses from NTNU are usually published to [nva.sikt.no](https://nva.sikt.no). For entries that are not published, the link can be removed. |

You can attach links to any extra material after the PDF link: ``&middot; [Poster](./<YEAR>/<FILE>.pdf)``.

## Upload from the GitHub website

1. Rename the PDF on your computer to match the file name above. GitHub keeps the name of the file you upload.
2. Open the year folder in the repository and click
    
    ``Add file > Upload files``
    
    then drag in the PDF. To create a folder for a new year, instead go to the repository root and drag in a folder named ``<YEAR>`` that contains the PDF.
3. Under the file list, select
    
    ``Create a new branch for this commit and start a pull request``.
    
    Name the branch ``add/<YEAR>-<AUTHOR>``, and click
    
    ``Propose changes``.
    
    On the next page, click
    
    ``Create pull request``.
4. On the homepage of the repository, switch to your new branch with the branch menu above the file list, open ``README.md`` and click the pencil icon. Add the entry. You can preview your changes by clicking the **Preview** tab.
5. Click 

    ``Commit changes``
    
    and choose 
    
    ``Commit directly to the add/<YEAR>-<AUTHOR> branch``.
    
    The commit should be added to the pull request you opened in step 3.

If you do not have write access to the repository, GitHub makes a fork for you in step 3. 

## Upload with git

```sh
git checkout main && git pull
git checkout -b add/<YEAR>-<AUTHOR>
# Copy the PDF into <YEAR>/ and add the README entry
git add <YEAR>/<FILE>.pdf README.md
git commit -m "docs: add <AUTHOR> (<YEAR>) <TYPE>"
git push -u origin add/<YEAR>-<AUTHOR>
```

Then open a pull request against ``main`` on GitHub.
