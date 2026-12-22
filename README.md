# jnr-jenner-analytics-a-universal-system-for-inline-processing-with-multiple-languages
Jenner Analytics: a universal system for inline processing with multiple languages
    /*---
    c:/utl/jnr-jenner-analytics-a-universal-system-for-inline-processing-with-multiple-languages.sas
    ---*/

    Jenner Analytics a universal system for inline processing with multiple languages

    see
    https://tinyurl.com/2nnstyxu
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-a-universal-system-for-inline-processing-with-multiple-languages
     
    IBM designed PL/1 to be a universal language replacing scientific languages like
    FORTRAN, algorithmic languages like Algol, and decimal languages like COBOL.

    Jenner's approach is different it allows dropping down with inline code
    of other languages, to do what PL/1 was designed for.
    Think of it as something like this

    J-Jenner Code
    R-R code

    J Data area;
    J   radius=3;
    R   area = PI * &radius * &radius; /*-- run in R &radius from Jenner  --*/
    J   put area=;
    J run;

    Example of Jenner inline Code (Using modern parquet files)

     1.  DuckDB (Reads & writes parquet)
     2.  PSPP (Pipe DuckDB read parquet directly into pspp,csv to DuckDB paruet)
     3.  MATLAB(Open source octave clone. Yes using octave-parquet package?)
     4.  EXCEL (Read & write using parquet Power Tools add-in from MS AppSource?)
     5.  PYTHON (read & write parquet)
     6.  R (Read & write parquet)
     7.  PERL (Pipe DuckDB select from 'file parquet', write csv to DuckDB parquet)
     8.  EXCEL x SQL (see 4)
     9.  JavaScript (Read & write parquet)
     10. Gretl economics package (ODBC to DuckDB, DuckDB parquet to csv and vice versa)

    Jenner inline workflows in ten languages
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-I-inline-drop-down-to-duckdb-sql
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-II-drop-down-to-open-source-spss-run-regression
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-III-inline-drop-down-to-open-source-matlab-summarize-data
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-IV-inline-drop-down-to-poweshell-add-column-to-excell-sheet
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-V-proc-python-macro-wrapper-and-resolving-macro-triggers-within-python
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-VI-proc-R-macro-wrapper-and-resolving-macro-triggers-within-R
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-VII-inline-drop-down-to-perl
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-VIII-excel-update-sheet-in-place-using-sql-keeping-all-formatting
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-VIX-javascript-intractive-web-pages.sas
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-X-drop-down-to-open-source-gretl-econometrics-regression

    Example of running the above in Linux using Windows WSL Ubuntu Linux (Change slc to Jenner)
    https://github.com/rogerjdeangelis/altair-slc-running-ubuntu-linux-from-windows-using-ms-wsl
    https://github.com/rogerjdeangelis/altair-slc-running-pspp-the-spss-clone-in-linux-within-windows-using-ms-wsl

    Jenner Analytics supports single workflows with inline drop-downs to these ten languages.
    The Jenner macro language enhances the integration.
    Jenner can interface via a CLI, ODBC, Jenner drivers, and pass-throughs.

    Four ways to pass data and code
    Jenner can pass files, macro variables, macro code and blocks of storage between languages. 
    It connects through a CLI, ODBC, Jenner drivers and pass-throughs. 

    Parquet is the preferred file type to pass to other languages.
    SAS does not support reading and writing parquet file on a power 
    local workstation in SAS 9.4. 
    Parquet is only supported in the Viya Compute Server programming environment.

    Example of inline Code (Using modern parquet files)

     1.  DuckDB (Reads & writes parquet)
     2.  PSPP (Pipe DuckDB read parquet directly into pspp,csv to DuckDB paruet)
     3.  MATLAB(Open source octave clone. Yes using octave-parquet package?)
     4.  EXCEL (Read & write using parquet PowerTools add-in from MS AppSource?)
     5.  PYTHON (read & write parquet)
     6.  R (Read & write parquet)
     7.  PERL (Pipe DuckDB select from 'file parquet', write csv to DuckDB parquet)
     8.  EXCEL x SQL (see 4)
     9.  JavaScript (Read & write parquet)
     10. Gretl econonics package (ODBC to DuckDB, DuckDB parquet to csv and vice versa)

     If any link in the chain fails, a single DuckDB command converts between 
     CSV and Parquet in both directions. R and Python can also do the conversion.
     
     The Jenner macro language is more than a text generator 
     
      1  Jenner macros can read and write files and read sas binary datasets.

      2  Mappings/Lookups
         %put %sysfunc(date(),Year.);
         December 21, 2026

      3  Create a time-stamped table
         %let today = %sysfunc(today(), Year.);
         %let name  = %upcase(%sysfunc(catx(_, sales, &today)));
         data &name; set sashelp.class; run;
         Creates time-stamped dataset sales
         NOTE: The data set SALES_2026 has 19 observations and 5 variables.

      4  Create a macro array and iterate over cells
         %jnr_array(case=list,arrayname=fun,values=min max mean median);
         proc sql;
           select
             %jnr_do_overx(arrayName=fun,code=?(age) as age_?, between=',')
           from
             sashelp.class
         ;quit;

           age_min   age_max  age_mean  age_median
          ----------------------------------------
             11         16    13.15789      13

      5  Read and write modern file types like parquet files, in addition to sas7bdats.
         Read and write. Libname parquet is not available on the local power
         workstation. Only available in Viya.
         Parquet files supports labels, formats and informats.
         Parquet reads columns eliminating reading unmeeded data.
    
