## UCSC Xena
### Google Summer of Code, 2019

### Thank You Note
It was a pleasure working under my mentors Mary and Yunhai. Thank you for the constant guidance and valuable feedback whenever I was stuck. I express my heartfelt gratitude to Mary, Yunhai, the whole Xena team and Google for making the last four months such a rewarding experience!

### About

GDC (Genomic Data Commons) Hub of Xenabrowser fetches data from the GDC repository: https://portal.gdc.cancer.gov/repository via the GDC API. However, the data on the Xena was not updated. GDC hub data was updated on release 10, roughly 1.5 yrs ago. This project mainly revolved around updating data on xena with the current release (release 18). We also added some new datatypes and new projects into the hub.
  
### Usage

A command line interface has been added to the pipeline. One can use the pipeline via this CLI or by importing the module in their project. Examples and detailed instructions can be found in the project [readme page](https://github.com/ucscXena/xena-GDC-ETL/blob/master/README.rst).

### Project Status
<details>
  <summary><b>List of Commits</b></summary>
  <table>
<tr><th>Commit SHA</th><th>Date</th><th>Commit Message</th></tr>
<tr><th>4b97675</th><th>Mon Aug 5 21:53:58 2019 +0530</th><th>Add GDCAPIPhenoset (#91)</th></tr>
<tr><th>5ce4f9b</th><th>Thu Aug 1 00:02:50 2019 +0530</th><th>Update illuminaMethyl probemaps (#92)</th></tr>
<tr><th>674ff02</th><th>Mon Jul 29 21:47:39 2019 +0530</th><th>Reorder merge (#90)</th></tr>
<tr><th>43ed7d8</th><th>Thu Jul 18 23:14:55 2019 +0530</th><th>Rename GDC_Description --> description (#89)</th></tr>
<tr><th>ce3eb0e</th><th>Tue Jul 16 21:48:21 2019 +0530</th><th>Drop samples having no genomic data (#85)</th></tr>
<tr><th>444ea2b</th><th>Fri Jul 12 21:59:30 2019 +0530</th><th>Remove columns having `list` datatype (#82)</th></tr>
<tr><th>b6d1db2</th><th>Thu Jul 11 21:45:22 2019 +0530</th><th>Filter for blood derived samples in CNV data (#67)</th></tr>
<tr><th>f61df68</th><th>Thu Jul 11 09:59:34 2019 +0530</th><th>Remove _EVENT and _TIME_TO_EVENT in the survival data files (#66)</th></tr>
<tr><th>2aed475</th><th>Tue Jul 9 00:05:10 2019 +0530</th><th>Add XLSX file format (#70)</th></tr>
<tr><th>953823c</th><th>Mon Jul 8 22:17:40 2019 +0530</th><th>Change GISTIC name and add note to metadata json (#77)</th></tr>
<tr><th>cabf0c2</th><th>Wed Jul 3 23:05:57 2019 +0530</th><th>template.gistic.meta.json: Add min and max (#65)</th></tr>
<tr><th>58873ce</th><th>Wed Jul 3 04:29:10 2019 +0530</th><th>Add STARCounts data (#58)</th></tr>
<tr><th>1da9adc</th><th>Mon Jul 1 10:29:21 2019 +0530</th><th>Add GISTIC datatype (#50)</th></tr>
<tr><th>ffb5834</th><th>Tue Jun 25 00:20:29 2019 +0530</th><th>Add GDC_Description to metadata json file (#51)</th></tr>
<tr><th>af824a7</th><th>Thu Jun 20 23:30:56 2019 +0530</th><th>Add cnv to valid_dtype (#49)</th></tr>
<tr><th>0e7cbdf</th><th>Thu Jun 20 00:30:51 2019 +0530</th><th>Add a CLI option to delete raw data upon generation of xena_matrix (#47)</th></tr>
<tr><th>073d6f3</th><th>Mon Jun 17 21:46:52 2019 +0530</th><th>Instead of None return file_dict if file_dict empty (#46)</th></tr>
<tr><th>4068101</th><th>Mon Jun 17 21:46:29 2019 +0530</th><th>Improve logging (#44)</th></tr>
<tr><th>eb39c9a</th><th>Fri Jun 14 23:01:06 2019 +0530</th><th>Use read_csv with sep="\t" instead of read_table (#42)</th></tr>
<tr><th>0f607b1</th><th>Thu Jun 13 11:01:23 2019 +0530</th><th>Log a unfinished.json file (#43)</th></tr>
<tr><th>56af720</th><th>Thu Jun 13 10:58:55 2019 +0530</th><th>Add retry functionality in download (#41)</th></tr>
<tr><th>ff886fc</th><th>Fri Jun 7 10:39:34 2019 +0530</th><th>test_gdc.py: Fix test_get_samples_clinical test (#40)</th></tr>
<tr><th>18590a4</th><th>Mon Jun 3 23:41:57 2019 +0530</th><th>Lint fixes (#37)</th></tr>
<tr><th>3eb644e</th><th>Mon Jun 3 21:33:41 2019 +0530</th><th>README: Update CLI docs (#35)</th></tr>
<tr><th>608aec8</th><th>Sat Jun 1 16:47:14 2019 +0530</th><th>Add --version command</th></tr>
<tr><th>9bbd796</th><th>Fri May 31 21:45:09 2019 +0530</th><th>Remove gdc2xena as an entry point</th></tr>
<tr><th>10bf05f</th><th>Fri May 31 20:40:43 2019 +0530</th><th>Add test for subcomm</th></tr>
<tr><th>4350770</th><th>Fri May 31 10:44:29 2019 +0530</th><th>CI: Test for min requirements (#33)</th></tr>
<tr><th>cd664a0</th><th>Wed May 29 01:15:24 2019 +0530</th><th>xena_dataset: Add tests for read_biospecimen(), read_clinical() (#26)</th></tr>
<tr><th>5f407f1</th><th>Wed May 29 01:12:42 2019 +0530</th><th>Update docs for CLI (#30)</th></tr>
<tr><th>1b6e79d</th><th>Mon May 13 21:12:14 2019 +0530</th><th>Add test for `gdc_check_new` (#24)</th></tr>
<tr><th>59682e1</th><th>Mon Apr 29 20:10:38 2019 +0530</th><th>tests: Use pytest.fixture for better readability</th></tr>
<tr><th>4a14dde</th><th>Mon Apr 29 18:03:06 2019 +0530</th><th>merge_xena.py: Move merge_xena into utils</th></tr>
<tr><th>a5efefc</th><th>Mon Apr 29 13:04:37 2019 +0530</th><th>test_metadata: Mock data to fix assertion errors</th></tr>
<tr><th>2baa944</th><th>Mon Apr 29 11:51:17 2019 +0530</th><th>equal_matrices: Fix deprecation error</th></tr>
<tr><th>b4f0b54</th><th>Mon Apr 29 03:11:28 2019 +0530</th><th>Add tests for CLI</th></tr>
<tr><th>8c7f412</th><th>Mon Apr 29 02:53:41 2019 +0530</th><th>Lint fixes</th></tr>
<tr><th>8a16276</th><th>Mon Apr 29 02:44:24 2019 +0530</th><th>Set up parser for gdc_check_new</th></tr>
<tr><th>a63cd8a</th><th>Mon Apr 29 01:33:06 2019 +0530</th><th>Move make_metadata into utils</th></tr>
<tr><th>b07238b</th><th>Sun Apr 28 20:57:32 2019 +0530</th><th>Add tests for equal_matrices</th></tr>
<tr><th>8fcadb3</th><th>Tue Apr 16 19:26:21 2019 +0530</th><th>Remove scripts/__init__.py</th></tr>
<tr><th>fae777e</th><th>Tue Apr 16 19:24:57 2019 +0530</th><th>Add test for exception in search function</th></tr>
<tr><th>22e3460</th><th>Tue Apr 16 01:42:06 2019 +0530</th><th>CI: Enable pip install</th></tr>
<tr><th>1a1f612</th><th>Sun Apr 14 23:20:32 2019 +0530</th><th>Add tests for parsing</th></tr>
<tr><th>c634a8a</th><th>Sat Apr 13 01:01:33 2019 +0530</th><th>Code cleanup: Move equal_matrices into utils</th></tr>
<tr><th>0218f47</th><th>Mon Apr 8 20:53:18 2019 +0530</th><th>tests: Add CI marker and add test for gdc.search(...) method (#22)</th></tr>
<tr><th>9c02adc</th><th>Mon Apr 8 18:39:49 2019 +0530</th><th>setup.cfg: Ignore some linting rules</th></tr>
<tr><th>4c11c57</th><th>Mon Apr 8 18:39:28 2019 +0530</th><th>scripts/: Use METADATA_VARIABLES and METADATA_TEMPLATE as constants</th></tr>
<tr><th>ff691b8</th><th>Mon Apr 8 18:38:19 2019 +0530</th><th>utils.py: Create utils.py and move mkdir_p into it</th></tr>
<tr><th>f178028</th><th>Mon Apr 8 18:32:26 2019 +0530</th><th>Add CONTRIBUTING guide</th></tr>
<tr><th>919c375</th><th>Tue Mar 19 06:41:53 2019 +0530</th><th>Add travis CI and preliminary tests (#12)</th></tr>
<tr><th>7d272b7</th><th>Mon Mar 11 10:51:45 2019 +0530</th><th>Add requirements.txt (#10)</th></tr>
</table>

</details>

The pipeline can be found [here](https://github.com/ucscXena/xena-GDC-ETL).

- **Completed Work**
  - Updation of `TARGET` and `TCGA` data in the GDC Hub
  - New datatypes `GISTIC`, `STARCounts` and `CNV` have been added
  - New projects `CPTAC-3`, `NCICCR-DLBCL` and `CTSP-DLBCL` have been added

- **Incomplete Work**
   - New projects `HCMI`, `ORGANOID-PANCREATIC`, `MMRF-COMPASS` and `CGCI-BLGSP`

- **Future Work**
  - Proper handling of `list` fields
  - Better reporting of error messages
  - Migration to GraphQL API from the current REST API

### Links
- [Link](https://github.com/ucscXena/xena-GDC-ETL) to the pipeline
- [Link](https://xenabrowser.net/datapages/?hub=http://ec2-54-173-27-213.compute-1.amazonaws.com:4444) to the hub (development)
- [Link](https://xenabrowser.net/datapages/?host=https%3A%2F%2Fgdc.xenahubs.net&removeHub=https%3A%2F%2Flocal.xena.ucsc.edu%3A7223) to the hub (production)
- [Link](https://github.com/ucscXena/xena-GDC-ETL/commits?author=ayan-b) to the list of commits
