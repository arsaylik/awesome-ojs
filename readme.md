# Awesome OJS [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Open source software for managing and publishing scholarly journals.

[Open Journal Systems](https://pkp.sfu.ca/software/ojs/) (OJS) is made by the [Public Knowledge Project](https://pkp.sfu.ca/) (PKP), and more than 50,000 active journals around the world use it. This list collects plugins, themes, tools and resources for it. Many entries also work with its sister applications, [Open Monograph Press](https://pkp.sfu.ca/software/omp/) (OMP) and [Open Preprint Systems](https://pkp.sfu.ca/software/ops/) (OPS).

Every entry was checked when it was added: the link works, and the project is either official or was updated in the last two years. Check the plugin gallery or the project page for the OJS versions it supports.

## Contents

- [Official](#official)
- [Installation and Deployment](#installation-and-deployment)
- [Themes](#themes)
- [Plugins](#plugins)
  - [Editorial Workflow](#editorial-workflow)
  - [Metadata and Identifiers](#metadata-and-identifiers)
  - [Discovery and Open Science](#discovery-and-open-science)
  - [Full Text and Galleys](#full-text-and-galleys)
  - [Statistics and Metrics](#statistics-and-metrics)
  - [Security and Sign-in](#security-and-sign-in)
  - [Preservation](#preservation)
  - [Site and Administration](#site-and-administration)
- [Migration and Import](#migration-and-import)
- [Production Tools](#production-tools)
- [Developer Tools](#developer-tools)
- [Data and Research Tools](#data-and-research-tools)
- [Documentation](#documentation)
- [Learning and Community](#learning-and-community)
- [Research](#research)

## Official

- [OJS](https://github.com/pkp/ojs) - Source code of Open Journal Systems.
- [pkp-lib](https://github.com/pkp/pkp-lib) - Shared library behind OJS, OMP and OPS, and home of the main issue tracker.
- [OMP](https://github.com/pkp/omp) - Open Monograph Press, the sister application for scholarly books.
- [OPS](https://github.com/pkp/ops) - Open Preprint Systems, the sister application for preprint servers.
- [Download OJS](https://pkp.sfu.ca/software/ojs/download/) - Official release packages and version history.
- [Plugin Gallery](https://github.com/pkp/plugin-gallery) - Data behind the in-app plugin gallery, and the place to submit a new plugin.
- [Plugin Compatibility](https://pkp.github.io/plugin-compatibility/) - Automatically generated table of gallery plugins and the versions they support.

## Installation and Deployment

- [pkp/containers](https://github.com/pkp/containers) - Official OCI (Docker) image generator for OJS, OMP and OPS, with a ready Docker Compose setup.
- [dojo](https://github.com/marcbria/dojo) - Ansible playbooks for a Debian server that runs OJS and OMP in Docker behind Traefik.
- [ojs_updater](https://github.com/ubffm/ojs_updater) - Command-line tool that upgrades a single OJS installation to a newer release.
- [ojsExtraTools](https://github.com/marcbria/ojsExtraTools) - Bash helper scripts to upgrade and maintain OJS, including dockgradeMe for upgrades across several versions.
- [PKP URL Health Monitor](https://github.com/marcbria/pkpUrlDashboard) - Finds routing and redirect problems in OJS and OMP sites behind a reverse proxy.

## Themes

- [Default Manuscript](https://github.com/pkp/defaultManuscript) - Clean boxed layout that looks like a paper document.
- [Bootstrap 3](https://github.com/pkp/bootstrap3) - Community theme built on Bootstrap 3, with many ready colour variants.
- [Classic](https://github.com/pkp/classic) - Official theme built on colour and font contrasts from literary classicism.
- [Health Sciences](https://github.com/pkp/healthSciences) - Official theme designed for legibility, first made for health science journals.
- [Immersion](https://github.com/pkp/immersion) - Official theme with full-page visuals, large type and bold colour blocks.
- [Pragma](https://github.com/pkp/pragma) - Official theme for OJS 3.2 and later.
- [Ammonite](https://github.com/Godoy0722/ammoniteTheme) - Clean, modern theme for journals organised by categories (OJS 3.4+).
- [SMW Immersion](https://github.com/Godoy0722/smwImmersion) - Immersion-based theme made for the journal Swiss Medical Weekly.
- [Individualize](https://github.com/NateWr/individualizeTheme) - Lets editors change the design and layout of the journal without code.
- [Material](https://github.com/madi-nuralin/material) - Community theme for OJS 3.5.
- [Gopher](https://github.com/UMNLibraries/ojs-gopher-theme) - Simple, modern theme with a focus on accessibility, from University of Minnesota Libraries.
- [Academic Free](https://github.com/openjournalteam/academicFree) - Free theme from Open Journal Theme.

## Plugins

OJS already ships with many plugins, such as Crossref, DataCite, DOAJ, Google Scholar, the PDF viewer, static pages and citation styles. The entries below are extras you install from the plugin gallery or from source.

### Editorial Workflow

- [QuickSubmit](https://github.com/pkp/quickSubmit) - Adds published or back-issue articles without the full editorial workflow.
- [Review Reminder](https://github.com/lepidus/reviewReminder) - Emails reviewers before their review is due.
- [Authors History](https://github.com/lepidus/authorsHistory) - Lists every earlier submission of each contributor in the submission view.
- [Custom Questions](https://github.com/lepidus/customQuestions) - Adds your own questions to the submission wizard.
- [Toggle Required Metadata](https://github.com/lepidus/toggleRequiredMetadata) - Makes affiliation, biography or ORCID iD required for contributors.
- [Author Requirements](https://github.com/pkp/authorRequirements) - Makes selected author fields optional.
- [Delete Incomplete Submissions](https://github.com/lepidus/deleteIncompleteSubmissions) - Lets editors clean up submissions that were never finished.
- [Predefined Reviewing Interests](https://github.com/lepidus/selectionOfReviewingInterests) - Replaces free-text reviewing interests with a fixed list.
- [Download Reviews](https://github.com/paradigm-publishing/ojs-plugin-download-reviews) - Downloads the reviews of a submission as PDF or XML.
- [Text Editor Extras](https://github.com/pkp/textEditorExtras) - Adds image upload, HTML source editing and tables to the rich text editor.
- [Allowed Uploads](https://github.com/ajnyga/allowedUploads) - Limits which file types authors can upload.
- [iThenticate](https://github.com/pkp/plagiarism) - Sends submissions to iThenticate for similarity checking.
- [Web of Science Reviewer Locator](https://github.com/clarivate/wos_reviewer_locator_plugin_ojs) - Suggests reviewers from Web of Science (needs a Clarivate subscription).
- [Web of Science Reviewer Recognition](https://github.com/clarivate/wos_reviewer_recognition_plugin_ojs_3) - Lets reviewers get credit for their reviews in Web of Science.
- [Dossier Manager](https://github.com/cboulanger/ojs-dossier-manager) - Plans special issues and thematic sections with invited contributions, personal submission links and deadline reminders (OJS 3.5).
- [Editor Assignments](https://github.com/cboulanger/ojs-editor-assignments) - Lists each editor's active submissions for journal managers and lets them reassign or remove editors (OJS 3.5).
- [Document Preview](https://github.com/cboulanger/ojs-document-preview) - Previews DOCX, ODT, PDF and image submission files in the browser without downloading them (OJS 3.5).
- [Forthcoming](https://github.com/tsv-fi/forthcoming) - Lists articles published ahead of print on a Forthcoming page and keeps their URL and DOI when they later move into an issue.

### Metadata and Identifiers

- [Crossref Reference Linking](https://github.com/pkp/crossrefReferenceLinking) - Sends article references with the Crossref DOI deposit and links them to their DOIs.
- [Funding](https://github.com/pkp/funding) - Adds funding data from the Crossref Funder Registry.
- [ROR](https://github.com/withanage/ror) - Adds Research Organization Registry names to author affiliations in OJS 3.4 (built in from 3.5).
- [mEDRA](https://github.com/pkp/medra) - Exports and registers DOIs with the mEDRA agency.
- [DOI in TOC](https://github.com/lepidus/doiInSummary) - Shows article DOIs in the issue table of contents and on the home page.
- [DOI for Translation](https://github.com/lepidus/DoiForTranslation) - Creates submissions that are translations of other articles.
- [JATS Template](https://github.com/pkp/jatsTemplate) - Generates a basic JATS XML document for each article (built into OJS from 3.5).
- [OAI JATS](https://github.com/pkp/oaiJats) - Serves JATS XML through the OAI-PMH interface (built into OJS from 3.5).
- [OpenAIRE](https://github.com/Academic-Journals-cz/openAIRE) - Exposes metadata in the OpenAIRE Guidelines v4 format over OAI-PMH.
- [geoMetadata](https://github.com/TIBHannover/ojs-geo-metadata-plugin) - Captures the geospatial properties of articles on a map and shares them (OJS 3.3).
- [Index Copernicus Export](https://github.com/saddamalsalfi/ojs-index-copernicus-export) - Exports issues as schema-validated Index Copernicus XML.
- [Wikidata QuickStatements Export](https://github.com/saddamalsalfi/ojs-quickstatements-export) - Exports issues and articles to Wikidata through QuickStatements.
- [RePEc](https://github.com/lepidus/repec) - Publishes journal metadata in ReDIF format for RePEc indexing.
- [Zenodo](https://github.com/pkp/zenodo) - Exports articles to Zenodo.
- [PubMed Central](https://github.com/pkp/pubmedCentral) - Exports articles for PubMed Central.
- [COinS](https://github.com/pkp/coins) - Embeds OpenURL COinS so reference managers can pick up articles.
- [TR Dizin Export](https://github.com/ojs-services/trdizin) - Exports issue metadata as the JSON file that TR Dizin, the national journal index of Türkiye, takes for upload (OJS 3.3).

### Discovery and Open Science

- [Open Graph](https://github.com/ajnyga/openGraph) - Adds Open Graph tags so shared links show a proper preview.
- [Shariff](https://github.com/ojsde/shariff) - Social media share buttons that do not track visitors.
- [Lucene](https://github.com/pkp/lucene) - Replaces the built-in search with Apache Solr.
- [OA Switchboard](https://github.com/lepidus/OASwitchboard) - Sends OA Switchboard messages automatically when an article is published.
- [GetFTR](https://github.com/getft/getft-ojs-plugin) - Shows GetFTR buttons for quick access to full text.
- [Hypothes.is](https://github.com/asmecher/hypothesis) - Adds Hypothes.is annotation to articles.
- [Plaudit](https://github.com/lepidus/plaudit) - Shows Plaudit endorsements on the article page.
- [Open Science Badges](https://github.com/NateWr/openScienceBadges) - Displays the Center for Open Science badges for open data, materials and preregistration.
- [Publication Facts Label](https://github.com/pkp/pflPlugin) - Shows readers a short label with facts about the article and the journal (built into OJS from 3.5.0-2).
- [Dataverse](https://github.com/lepidus/dataversePlugin) - Deposits research data in Dataverse during submission.
- [DISCO](https://github.com/Academic-Journals-cz/disco) - Discoverability companion that helps journals reach aggregators, indexing services and readers.

### Full Text and Galleys

- [docxConverter](https://github.com/Vitaliy-1/docxConverter) - Converts DOCX manuscripts into JATS XML inside OJS.
- [Texture](https://github.com/pkp/texture) - Integrates the Texture JATS XML editor.
- [Inline HTML Galley](https://github.com/ulsdevteam/inlineHtmlGalley) - Displays HTML galleys inside the article page.
- [IIIF Viewer](https://github.com/ub-unibe-ch/iiifViewer) - Opens image galleys in OpenSeadragon and IIIF manifests in Mirador.
- [Lens Viewer](https://github.com/withanage/lensGalleyBits) - Extended Lens viewer that supports both articles and books.

### Statistics and Metrics

- [Matomo](https://github.com/pkp/piwik) - Tracks usage with Matomo, an open source analytics tool.
- [Citations](https://github.com/RBoelter/citations) - Shows citation counts and a cited-by list from Scopus and Crossref.
- [View Counter](https://github.com/OJSBR/viewcounter) - Shows abstract views and downloads on article lists and pages.
- [Galleys and Abstract Stats](https://github.com/lepidus/galleysAndAbstractStats) - Shows access statistics for galleys and abstracts on the article page.
- [Site Statistics](https://github.com/tsv-fi/siteStatistics) - Builds a public statistics page for the whole site.
- [SciELO Submissions Report](https://github.com/lepidus/scieloSubmissionsReport) - Exports submission data as the CSV that SciELO asks for.
- [Reviewers Control Report](https://github.com/lepidus/ReviewersControlReport) - Lists the journal's reviewers with their completed reviews and average quality rating, and exports CSV reports.

### Security and Sign-in

- [Form Honeypot](https://github.com/ulsdevteam/pkp-formHoneypot) - Stops bot registrations with a hidden form field.
- [Akismet](https://github.com/ulsdevteam/pkp-akismet) - Checks new registrations against the Akismet spam service.
- [Better Password](https://github.com/ulsdevteam/pkp-betterPassword) - Enforces stronger password rules.
- [Clam AV](https://github.com/ulsdevteam/pkp-clamav) - Scans uploaded files with ClamAV and blocks known viruses.
- [Control Public Files](https://github.com/pkp/controlPublicFiles) - Limits who can upload public files and which file types they can upload.
- [OpenID](https://github.com/pkp/openid) - Sign-in through OpenID Connect providers such as Keycloak, ORCID, Google or Microsoft.
- [Shibboleth](https://github.com/pkp/shibboleth) - Sign-in through Shibboleth single sign-on.
- [Subscription SSO](https://github.com/asmecher/subscriptionSSO) - Hands subscription checks to an external web service.

### Preservation

- [PKP PN](https://github.com/pkp/pln) - Preserves published content in the free PKP Preservation Network.
- [Backup](https://github.com/pkp/backup) - Downloads backups of files and database from the admin area.
- [Portico](https://github.com/pkp/portico) - Exports published content to the Portico archive.
- [Cariniana](https://github.com/lepidus/carinianaPreservation) - Preserves Brazilian journals in the Cariniana network.
- [SWORD](https://github.com/pkp/sword) - Deposits articles into repositories over the SWORD protocol.

### Site and Administration

- [Custom Header](https://github.com/pkp/customHeader) - Adds custom content to the page header, such as verification tags or scripts.
- [Custom Locale](https://github.com/pkp/customLocale) - Changes interface text without editing locale files.
- [Default Translation](https://github.com/pkp/defaultTranslation) - Falls back to English where a translation is missing.
- [Browse By Section](https://github.com/pkp/browseBySection) - Lets visitors browse published articles by section.
- [Announcements Block](https://github.com/RBoelter/announcementsBlock) - Shows the latest announcements in the sidebar.
- [Keyword Cloud](https://github.com/lepidus/keywordCloud) - Shows a tag cloud of article keywords in the sidebar.
- [Navigation Block](https://github.com/mpbraendle/navigation) - Sidebar block for moving between articles and issues.
- [Google Fonts](https://github.com/NateWr/googleFonts) - Uses any Google Font, served locally so visitors are not tracked.
- [Partner Logos](https://github.com/NateWr/partnerLogos) - Shows a gallery of partner or supporter logos.
- [EditorialBio](https://github.com/ulsdevteam/pkp-editorialBio) - Publishes editorial board biographies as pages.
- [Plugin Update Notification](https://github.com/lepidus/pluginUpdateNotification) - Notifies admins when a gallery plugin has an update.
- [Admin Notification Manager](https://github.com/ulsdevteam/pkp-adminNotificationManager) - Stops site admins from getting every journal's email notifications.
- [Log Viewer](https://github.com/touhidurabir/logViewer) - Reads and manages log files from the admin area (3.5+).
- [Scheduled Task Manager](https://github.com/touhidurabir/scheduledTaskManager) - Web interface for scheduled tasks (3.5+).
- [Indexing Page Manager](https://github.com/ojs-services/indexingPageManager) - Shows the indexes and databases a journal is listed in as a logo gallery on its own page.

## Migration and Import

- [Full Journal Transfer](https://github.com/lepidus/fullJournalTransfer) - Transfers a whole journal, with its private data, between OJS 3.4 installations.
- [ojsxml](https://github.com/ualbertalib/ojsxml) - Converts a CSV file into OJS Native XML for bulk import.
- [KNAW HuC ojs-tools](https://github.com/knaw-huc/ojs-tools) - Tools that generate OJS Native XML files.
- [Article Importer](https://github.com/jonasraoni/articleImporter) - Imports A++ and JATS articles into OJS.
- [jats_to_ojs](https://github.com/biblhertz/jats_to_ojs) - Converts JATS XML into OJS Native XML.

## Production Tools

- [docxtojats-pipeline](https://github.com/editum/docxtojats-pipeline) - Converts DOC and DOCX files into JATS XML with automatic markup.
- [JATSWizard](https://github.com/editum/JATSWizard) - OJS plugin that connects the workflow to a DOCX-to-JATS conversion pipeline.
- [markdown-workflow](https://github.com/piero-g/markdown-workflow) - Pandoc-based layout workflow for journals using Markdown and YAML.

## Developer Tools

- [Plugin Template](https://github.com/pkp/pluginTemplate) - Starter template for new OJS and OMP plugins.
- [pkp-plugin-cli](https://github.com/pkp/pkp-plugin-cli) - Command-line tool for packaging and releasing plugins.
- [PKP GitHub Actions](https://github.com/pkp/pkp-github-actions) - GitHub Actions that test OJS, OMP, OPS, pkp-lib and plugins.
- [datasets](https://github.com/pkp/datasets) - Database dumps from the integration test suite, useful for local testing.
- [UI Library](https://github.com/pkp/ui-library) - Design pattern and component library for the PKP applications.
- [citeproc-php](https://github.com/pkp/citeproc-php) - CSL citation processor for PHP, used by OJS for citation formats.

## Data and Research Tools

- [OJS Scraper Starter Kit](https://github.com/IlhamriSKY/OJS-scraper-starterkit) - Python starter kit for scraping journal sites that run OJS.
- [Global Usage of OJS](https://pkp.sfu.ca/software/ojs/usage-data/) - Statistics on active OJS journals worldwide.
- [PKP Beacon Data](https://doi.org/10.7910/DVN/OCZNVY) - Open dataset of publications from journals and presses that use PKP software, built from the PKP beacon.

## Documentation

- [PKP Docs Hub](https://docs.pkp.sfu.ca/) - Home of all official guides.
- [Learning OJS 3](https://docs.pkp.sfu.ca/learning-ojs/) - Complete user guide for every role, from author to journal manager.
- [Admin Guide](https://docs.pkp.sfu.ca/admin-guide/) - Installing, configuring, securing and troubleshooting a PKP application.
- [Securing Your System](https://docs.pkp.sfu.ca/admin-guide/en/securing-your-system) - Security checklist for administrators.
- [Data Import and Export](https://docs.pkp.sfu.ca/admin-guide/en/data-import-and-export) - How to move users, issues and articles in and out of OJS.
- [Upgrade Guide](https://docs.pkp.sfu.ca/dev/upgrade-guide/) - Step-by-step guide to upgrading OJS, OMP and OPS.
- [Developer Documentation](https://docs.pkp.sfu.ca/dev/) - Architecture, coding conventions and contribution workflow.
- [REST API](https://docs.pkp.sfu.ca/dev/api/) - Reference for the OJS REST API.
- [Plugin Guide](https://docs.pkp.sfu.ca/dev/plugin-guide/) - How to write plugins.
- [Theming Guide](https://docs.pkp.sfu.ca/pkp-theming-guide/) - How to build and customise themes.
- [Crossref Manual](https://docs.pkp.sfu.ca/crossref-ojs-manual/) - Setting up DOI registration with Crossref.
- [DOI Guide](https://docs.pkp.sfu.ca/doi-plugin/) - Assigning and managing DOIs.
- [ORCID Guide](https://docs.pkp.sfu.ca/orcid/) - Setting up ORCID integration.
- [Google Scholar Indexing](https://docs.pkp.sfu.ca/google-scholar/) - Getting articles indexed in Google Scholar.
- [Indexing Guide](https://docs.pkp.sfu.ca/indexing-guide/) - Getting a journal into indexes and databases.
- [Getting Found, Staying Found](https://docs.pkp.sfu.ca/getting-found-staying-found/) - Improving discoverability and long-term access.
- [DOAJ Guide](https://docs.pkp.sfu.ca/doaj/) - Applying to the Directory of Open Access Journals.
- [Starting a Journal](https://docs.pkp.sfu.ca/starting-a-journal/) - Planning a new journal before setting up OJS.
- [Journal Policies and Workflows](https://docs.pkp.sfu.ca/journal-policies-workflows/) - Writing editorial policies and planning workflows.
- [Metadata Practices](https://docs.pkp.sfu.ca/metadata-practices/) - Good metadata habits for editors and authors.
- [Multilingual Guide](https://docs.pkp.sfu.ca/multiling-guide/) - Running a journal in more than one language.
- [Designing Your Journal](https://docs.pkp.sfu.ca/designing-your-journal/) - Visual design without writing code.
- [Accessible Content](https://docs.pkp.sfu.ca/accessible-content/) - Making articles and the journal site accessible.
- [GDPR Guide](https://docs.pkp.sfu.ca/gdpr/) - Data protection for journals.
- [Plan S Guide](https://docs.pkp.sfu.ca/plan-s/) - Meeting Plan S requirements with OJS.
- [Translating Guide](https://docs.pkp.sfu.ca/translating-guide/) - How to translate PKP software.
- [PKP PN Guide](https://docs.pkp.sfu.ca/pkp-pn/) - Using the PKP Preservation Network.
- [Plugin Inventory](https://docs.pkp.sfu.ca/plugin-inventory/en/) - How to install, enable and configure plugins, with links to the documentation of existing plugins.

## Learning and Community

- [PKP School](https://pkpschool.sfu.ca/) - Free self-paced online courses for editors and journal managers.
- [PKP Community Forum](https://forum.pkp.sfu.ca/) - Main place to ask questions and get help.
- [PKP Weblate](https://translate.pkp.sfu.ca/) - Translation platform for PKP software.
- [Contributing to PKP](https://docs.pkp.sfu.ca/contributing/) - Ways to contribute code, documentation and translations.
- [PKP Policy on AI](https://pkp.sfu.ca/pkp-policy-ai/) - Rules for AI-assisted contributions.
- [OJS-de.net](https://ojs-de.net/) - German-speaking OJS community with guides and news.
- [PKP News](https://pkp.sfu.ca/category/news/) - Release announcements and project news.

## Research

- [Open Journal Systems: An example of open source software for journal management and publishing](https://doi.org/10.1108/07378830510636300) - John Willinsky, Library Hi Tech, 2005.
- [Recalibrating the scope of scholarly publishing: A modest step in a vast decolonization process](https://doi.org/10.1162/qss_a_00228) - Khanna et al., Quantitative Science Studies, 2022.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](contributing.md) first.
