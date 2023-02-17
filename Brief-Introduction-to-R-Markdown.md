A guide of R markdown can be found in [R Markdown Cookbook](https://bookdown.org/yihui/rmarkdown-cookbook/) (The following introduction to R markdown is referencing this cookbook)


- The R markdown document contains a combination of YAML (metadata), text (narratives), and code chunks.

## Installation
To start developing nicely formatted documents in R markdown, there is a few things need to be installed:

1. R ([R Core Team 2022](https://bookdown.org/yihui/rmarkdown-cookbook/installation.html#ref-R-base)) and Rstudio ([https://www.rstudio.com](https://www.rstudio.com/))
2. R package rmarkdown 
    - To install: directly in the R console, type `install.packages("rmarkdown")`
3. Pandoc [skip if using Rstudio as IDE, Pandoc is automatically installed along with Rstudio]  
To check if Pandoc is installed, use `rmarkdown::find_pandoc()`
4. R package TinyTeX: TinyTex is a lightweight LaTeX distribution that is relatively small in size compared to other traditional options including MiKTeX, MacTeX, and TeX Live. TinyTex allows users to create PDF documents from R markdown
    - To install:
        
        ```r
        install.packages("tinytex")
        tinytex::install_tinytex()
        
        # to uninstall TinyTeX, run
        # tinytex::uninstall_tinytex()
        ```
        

## How does it work with PDF documents generated from R markdown?

When R Markdown is converted to PDF, knitr converts R mardown file to Markdown; Pandoc converts Markdown and any parameters specified within the YAML frontmatter (e.g., `title`, `author`, and `date`) to an intermediate LaTeX document. The R package **tinytex,** then, compiles the LaTeX documents to PDF.

## Components of an R Markdown

1. **YAML metadata**: is used to customize the document format. It contains information that can affect the code, content, and the rendering process. More information on [YAML metadata block]([https://pandoc.org/MANUAL.html#extension-yaml_metadata_block](https://pandoc.org/MANUAL.html#extension-yaml_metadata_block)). 
    
    ```yaml
    ---
    output:
      pdf_document:
        latex_engine: lualatex
        includes:
          in_header: trend_format_hts.tex # LaTeX code in preamble
    fontsize: 12pt
    ---
    ```
    
    - **Preamble for LaTeX**
        - preamble is a place in a LaTeX document where users load certain LaTeX packages and set certain options (for formatting the layout of the document) if necessary
        - for PSRC document-maker, we have different layouts for different types of document  you are working on. The codes for these layouts are stored in a `.tex` file specified in `in_header:` within the YAML metadata block.
       - Working with LaTeX packages: Just like R, many packages are also available in LaTex. In the preamble for PSRC document-maker, many LaTex packages are called to create the document template (e.g. `fancyhdr` for making the header and footer, ragged2e for left-aligning the text). The packages are either already installed along with the tinyTex, or will be installed automatically when you first compile. However, there may be times that the packages couldn't be identified automatically, such as the package `datetime`. In these cases, users can manually install the package by typing `tinytex::tlmgr_install('datetime')` in the Rstudio console.
       - To add a LaTeX packages: there is a lot of other LaTeX packages out there that users can apply to customize the document. A quick way to list extra packages is adding `extra_dependencies:` under `pdf_document:` in the YAML metadata block like the following. The `subfig` LaTeX package allows users to create subfigures.
         ```yaml
         ---
         output:
           pdf_document:
             latex_engine: lualatex
             includes:
               in_header: trend_format_hts.tex # LaTeX code in preamble
             extra_dependencies: "subfig"
         fontsize: 12pt
         ---
         ```
2. **Narrative**: is the written text in the document. The text can simply be written in **the Markdown syntax** as in any text editor. But R markdown also allows some code embedded in the text to reference the analysis. More information see: [https://bookdown.org/yihui/rmarkdown-cookbook/document-elements.html#document-elements](https://bookdown.org/yihui/rmarkdown-cookbook/document-elements.html#document-elements)
    - In addition, users can also embed LaTeX codes within the narrative for specific formatting needs
3. **Code chunks**: Starting with ```` ```{} ```` and ending with ```` ``` ````, users can write codes in code chunks. In PSRC document-maker, the code chunks are mainly used to insert plots produced with R (and psrcplot) into the document. Users can also customize the behavior and output of code chunks through [chunk options]([https://bookdown.org/yihui/rmarkdown-cookbook/chunk-options.html#chunk-options](https://bookdown.org/yihui/rmarkdown-cookbook/chunk-options.html#chunk-options)) within the curly brackets `{}`. 
    
    code chunks usually starts with ```` ```{r} ````, meaning that R is the programming language being used in the code chunk
    

    ````md
    ```{r}
    ggplot(dataframe, aes(x=categories,y=share)) +
     geom_col()
    ```
    ````

    Other options can be added to specify the format of all code chunks or an individual code chunk

- chunk options:
    - global options: `knitr::opts_chunk$set()` can be called in **the first code chunk** in the document to set the default to all code chunks in the entire document
        
        ```r
        opts_chunk$set(echo=FALSE,            # hides the source code in the document
                       warning=FALSE,         # all warnings will be suppressed
                       message=FALSE,         # hide messages
                       fig.align = "center")  # center-align all figures
        ```
        
    - options for each code chunk: users can also specify options for individual code chunks as needed. The most used options
        - [**the size for figures**](https://bookdown.org/yihui/rmarkdown-cookbook/figure-size.html)
            
            Although there are a few different ways to change figure sizes, the best way is with `fig.width = 6` and `fig.height = 4` (units in inches). This command also changes the size of the figure when the user runs the code within Rstudio so that you can get a glimpse of what the figure will look like in the redered document. The other options will only show the figure with the dimensions you set in the document, but not in Rstudio.
            
        - **figure captions**: `fig.cap`
            
            ````md
            ```{r, fig.width = 6, fig.height = 4, fig.cap= "this is the caption"}
            ggplot(dataframe, aes(x=categories,y=share)) +
             geom_col()
            ```
            ````

