# Clause-to-phase map

EPUB 3.3, W3C Recommendation, 13 January 2026, and EPUB Reading Systems 3.3, W3C Recommendation, 17 October 2024. Both are tracked. One namespace, `https://hiltonroscoe.com/ns/gufo/epub33#`. No corrigendum is in force. EPUB Accessibility 1.1 is cited and is not tracked.

The pinned copies are `references/REC-epub-33-20260113.html` and `references/REC-epub-rs-33-20241017.html`. `formalize-everything` names the shortnames `epub-33` and `epub-rs-33`. The newest Recommendation of each shortname is the edition above.

## How this ontology refers to others

Each row was chosen before the axiom of that construct.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | Every core module |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| BCP 14, RFC 2119 (March 1997) and RFC 8174 (May 2017) | T5, same requirement-level construct | Import `https://hiltonroscoe.com/ns/gufo/markup#requirement-levels`. No second level class |
| XML 1.0 (Fifth Edition), 26 November 2008 | T5, same document, edition, and date as `https://hiltonroscoe.com/ns/gufo/xml#` | Import that ontology. `epub:XmlPublicationResource` subclasses `xml1:Document`. No owner axiom is false: the resource is still one well-formed document with one root element and one document type. External-entity and XInclude bans are narrowing. This ontology does not subclass `xml1:Element` for an XHTML or SVG content-document element |
| Namespaces in XML 1.0 (Third Edition), 8 December 2009 | Same document, edition, and date as gufo-xmlns. The owner class is `xmlns:NamespaceWellFormedDocument` | Not imported. That class's module pulls in the XML grammar closure. `epub:NamespaceWellFormedness` is the requirement on `epub:XmlPublicationResource`. It is not a subclass of the owner class |
| HTML Living Standard, undated | T2. Not the HTML5 Recommendation of 28 October 2014 modeled by `https://hiltonroscoe.com/ns/gufo/html#` | No import. `epub:XhtmlContentDocument` alignsWith `html:HtmlDocument` |
| SVG, latest recommended specification, undated | T2. Not the SVG 2 Candidate Recommendation of 6 October 2026, and that ontology declares no document class | No import. No alignment triple. `epub:SvgContentDocument` is the EPUB class |
| SMIL 3.0, 1 December 2008 | T2. Same date as `https://hiltonroscoe.com/ns/gufo/smil#`. `smil:SmilDocument` is not an XML 1.0 document class. An overlay is an XML 1.0 document with a closed element set | No import. `epub:MediaOverlay` alignsWith `smil:SmilDocument` |
| URL Standard, undated | T2. Not RFC 3986, which is what `https://hiltonroscoe.com/ns/gufo/uri#` models | No import. `epub:ContentUrl` alignsWith `uri:URI` |
| RFC 5646, September 2009 | T2. The BCP 47 ontology models RFC 5646 and RFC 4647 | No import. `epub:LanguageTag` alignsWith `bcp47:LanguageTag` |
| MathML 3.0 2nd Edition, 10 April 2014 | T2. Not MathML Core | Citation only. No MathML element classes |
| CSS Snapshot, CSS 2.1 (7 June 2011), CSS Writing Modes 3, CSS Text, and CSS Text Decoration | T4 or T2. The snapshot is not CSS 2.1. Prefixed properties are not CSS 2.1 properties | Citation only. `epub:StyleSheet` is the EPUB resource |
| UAX #9, UAX #15, Unicode latest, Infra, DOM, ECMAScript | T2 or T4. "Latest" and a dated annex are not treated as one edition | Citation only. The algorithms are not re-axiomatized |
| ZIP APPNOTE of 15 July 2020, font formats, image formats, and the other bibliography entries | T4 citation | No import. Byte layout and font-obfuscation XOR are recorded on those headings. `epub:EpubContainer` and `epub:ObfuscatedFont` carry the constructs |
| EPUB Accessibility 1.1, 17 October 2024 | T4 citation. Section 10 of EPUB 3.3 is non-normative | Not `markup:amends`. Not a tracked edition |
| Grove, XDM, XPath functions, serialization | Not incorporated | No import. No class of those namespaces |

## Phases

| Phase | What it covers |
|---|---|
| P1 | Introduction, terminology, conformance, and publication resources in EPUB 3.3 |
| P2 | OCF container, ZIP, encryption, signatures, obfuscation |
| P3 | Package document, metadata, manifest, spine, vocabularies |
| P4 | Content documents, XHTML, SVG, CSS, scripting, MathML |
| P5 | Navigation |
| P6 | Rendition and layout |
| P7 | Media overlays |
| P8 | EPUB Reading Systems 3.3, the whole recommendation |

A heading with no child heading is a leaf. A heading that has children is also a leaf when its own text states a requirement (`MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, or `SHALL NOT`). Other parent headings are not leaves. A requirement leaf is `encoded`. Any other leaf is `recorded`, with a rationale that names the publication or the class that carries the construct. `epub:specQuote` is unused.

## Type / token

`xml1:Document` classifies an XML publication resource. `xml1:Element` classifies a manifest item. `epub:CoreMediaType` is the closed set of core media type tokens. `epub:XmlCharacterEncoding` is the closed set UTF-8 and UTF-16. A content-document element is not a subclass of `xml1:Element`.


## Leaves

| Clause | Phase | Status | Term | Heading |
|---|---|---|---|---|
| `epub33:abstract` | P1 | recorded |  | Abstract |
| `epub33:sotd` | P1 | recorded |  | Status of This Document |
| `epub33:table-of-contents` | P1 | recorded |  | Table of Contents |
| `epub33:x1-1-overview` | P1 | recorded |  | 1.1 Overview |
| `x1-2-organization` | P1 | recorded |  | 1.2 Organization |
| `x1-3-1-relationship-to-html` | P4 | recorded |  | 1.3.1 Relationship to HTML |
| `x1-3-2-relationship-to-svg` | P4 | recorded |  | 1.3.2 Relationship to SVG |
| `x1-3-3-relationship-to-css` | P4 | recorded |  | 1.3.3 Relationship to CSS |
| `x1-3-4-relationship-to-mathml` | P4 | recorded |  | 1.3.4 Relationship to MathML |
| `x1-3-5-relationship-to-smil` | P7 | recorded |  | 1.3.5 Relationship to SMIL |
| `x1-3-6-relationship-to-url` | P1 | recorded |  | 1.3.6 Relationship to URL |
| `x1-4-terminology` | P1 | recorded |  | 1.4 Terminology |
| `x1-5-conformance` | P1 | recorded |  | 1.5 Conformance |
| `x1-6-authoring-shorthands` | P1 | recorded |  | 1.6 Authoring shorthands |
| `x2-epub-publication-conformance` | P1 | encoded | epub:Req_epub33_x2_epub_publication_conformance | 2. EPUB publication conformance |
| `x2-1-conformance-checking` | P1 | encoded | epub:Req_epub33_x2_1_conformance_checking | 2.1 Conformance checking |
| `x3-1-1-the-manifest-plane` | P3 | recorded |  | 3.1.1 The manifest plane |
| `x3-1-2-the-spine-plane` | P3 | recorded |  | 3.1.2 The spine plane |
| `x3-1-3-the-content-plane` | P1 | recorded |  | 3.1.3 The content plane |
| `x3-2-core-media-types` | P1 | encoded | epub:CoreMediaType | 3.2 Core media types |
| `x3-3-foreign-resources` | P1 | encoded | epub:ForeignResource | 3.3 Foreign resources |
| `x3-4-exempt-resources` | P1 | recorded |  | 3.4 Exempt resources |
| `x3-5-1-manifest-fallbacks` | P3 | encoded | epub:Req_epub33_x3_5_1_manifest_fallbacks | 3.5.1 Manifest fallbacks |
| `x3-5-2-1-html-audio-and-video-fallbacks` | P4 | encoded | epub:Req_epub33_x3_5_2_1_html_audio_and_video_fallbacks | 3.5.2.1 HTML audio and video fallbacks |
| `x3-5-2-2-html-img-fallbacks` | P4 | encoded | epub:Req_epub33_x3_5_2_2_html_img_fallbacks | 3.5.2.2 HTML img fallbacks |
| `x3-5-2-3-html-script-element` | P4 | recorded |  | 3.5.2.3 HTML script element |
| `x3-6-resource-locations` | P1 | encoded | epub:Req_epub33_x3_6_resource_locations | 3.6 Resource locations |
| `x3-7-data-urls` | P1 | encoded | epub:Req_epub33_x3_7_data_urls | 3.7 Data URLs |
| `x3-8-file-urls` | P1 | encoded | epub:Req_epub33_x3_8_file_urls | 3.8 File URLs |
| `x3-9-xml-conformance` | P1 | encoded | epub:XmlWellFormedness | 3.9 XML conformance |
| `x4-1-introduction` | P2 | recorded |  | 4.1 Introduction |
| `x4-2-1-introduction` | P2 | recorded |  | 4.2.1 Introduction |
| `x4-2-2-file-and-directory-structure` | P2 | encoded | epub:Req_epub33_x4_2_2_file_and_directory_structure | 4.2.2 File and directory structure |
| `x4-2-3-file-paths-and-file-names` | P2 | encoded | epub:Req_epub33_x4_2_3_file_paths_and_file_names | 4.2.3 File paths and file names |
| `x4-2-4-deriving-file-paths` | P2 | recorded |  | 4.2.4 Deriving file paths |
| `x4-2-5-urls-in-the-ocf-abstract-container` | P2 | encoded | epub:Req_epub33_x4_2_5_urls_in_the_ocf_abstract_container | 4.2.5 URLs in the OCF abstract container |
| `x4-2-6-1-inclusion-in-ocf-abstract-container` | P2 | encoded | epub:Req_epub33_x4_2_6_1_inclusion_in_ocf_abstract_container | 4.2.6.1 Inclusion in OCF abstract container |
| `x4-2-6-2-parsing-urls-in-the-meta-inf-directory` | P2 | encoded | epub:Req_epub33_x4_2_6_2_parsing_urls_in_the_meta_inf_directory | 4.2.6.2 Parsing URLs in the META-INF directory |
| `x4-2-6-3-1-container-file-container-xml` | P2 | encoded | epub:Req_epub33_x4_2_6_3_1_container_file_container_xml | 4.2.6.3.1 Container file ( container.xml ) |
| `x4-2-6-3-1-1-the-container-element` | P2 | encoded | epub:Req_epub33_x4_2_6_3_1_1_the_container_element | 4.2.6.3.1.1 The container element |
| `x4-2-6-3-1-2-the-rootfiles-element` | P2 | encoded | epub:Req_epub33_x4_2_6_3_1_2_the_rootfiles_element | 4.2.6.3.1.2 The rootfiles element |
| `x4-2-6-3-1-3-the-rootfile-element` | P2 | encoded | epub:Req_epub33_x4_2_6_3_1_3_the_rootfile_element | 4.2.6.3.1.3 The rootfile element |
| `x4-2-6-3-1-4-the-links-element` | P2 | recorded |  | 4.2.6.3.1.4 The links element |
| `x4-2-6-3-1-5-the-link-element` | P2 | encoded | epub:Req_epub33_x4_2_6_3_1_5_the_link_element | 4.2.6.3.1.5 The link element |
| `x4-2-6-3-1-6-examples` | P2 | recorded |  | 4.2.6.3.1.6 Examples |
| `x4-2-6-3-2-encryption-file-encryption-xml` | P2 | encoded | epub:Req_epub33_x4_2_6_3_2_encryption_file_encryption_xml | 4.2.6.3.2 Encryption file ( encryption.xml ) |
| `x4-2-6-3-2-1-the-encryption-element` | P2 | encoded | epub:Req_epub33_x4_2_6_3_2_1_the_encryption_element | 4.2.6.3.2.1 The encryption element |
| `x4-2-6-3-2-2-order-of-compression-and-encryption` | P2 | recorded |  | 4.2.6.3.2.2 Order of compression and encryption |
| `x4-2-6-3-3-manifest-file-manifest-xml` | P2 | recorded |  | 4.2.6.3.3 Manifest file ( manifest.xml ) |
| `x4-2-6-3-4-metadata-file-metadata-xml` | P2 | recorded |  | 4.2.6.3.4 Metadata file ( metadata.xml ) |
| `x4-2-6-3-5-rights-management-file-rights-xml` | P2 | recorded |  | 4.2.6.3.5 Rights management file ( rights.xml ) |
| `x4-2-6-3-6-digital-signatures-file-signatures-xml` | P2 | recorded |  | 4.2.6.3.6 Digital signatures file ( signatures.xml ) |
| `x4-2-6-3-6-1-the-signatures-element` | P2 | encoded | epub:Req_epub33_x4_2_6_3_6_1_the_signatures_element | 4.2.6.3.6.1 The signatures element |
| `x4-3-1-introduction` | P2 | recorded |  | 4.3.1 Introduction |
| `x4-3-2-zip-file-requirements` | P2 | encoded | epub:Req_epub33_x4_3_2_zip_file_requirements | 4.3.2 ZIP file requirements |
| `x4-3-3-ocf-zip-container-media-type-identification` | P2 | encoded | epub:Req_epub33_x4_3_3_ocf_zip_container_media_type_identification | 4.3.3 OCF ZIP container media type identification |
| `x4-4-1-introduction` | P2 | recorded |  | 4.4.1 Introduction |
| `x4-4-2-limitations` | P2 | recorded |  | 4.4.2 Limitations |
| `x4-4-3-obfuscation-key` | P2 | recorded |  | 4.4.3 Obfuscation key |
| `x4-4-4-obfuscation-algorithm` | P2 | recorded |  | 4.4.4 Obfuscation algorithm |
| `x4-4-5-specifying-obfuscated-fonts` | P2 | encoded | epub:ObfuscatedFont | 4.4.5 Specifying obfuscated fonts |
| `x5-1-introduction` | P3 | recorded |  | 5.1 Introduction |
| `x5-2-parsing-urls-in-the-package-document` | P3 | encoded | epub:Req_epub33_x5_2_parsing_urls_in_the_package_document | 5.2 Parsing URLs in the package document |
| `x5-3-1-the-dir-attribute-under-implemented` | P3 | recorded |  | 5.3.1 The dir attribute (under-implemented) |
| `x5-3-2-the-href-attribute` | P3 | encoded | epub:Req_epub33_x5_3_2_the_href_attribute | 5.3.2 The href attribute |
| `x5-3-3-the-id-attribute` | P3 | encoded | epub:Req_epub33_x5_3_3_the_id_attribute | 5.3.3 The id attribute |
| `x5-3-4-the-media-type-attribute` | P3 | recorded |  | 5.3.4 The media-type attribute |
| `x5-3-5-the-properties-attribute` | P3 | recorded |  | 5.3.5 The properties attribute |
| `x5-3-6-the-refines-attribute` | P3 | encoded | epub:Req_epub33_x5_3_6_the_refines_attribute | 5.3.6 The refines attribute |
| `x5-3-7-the-xml-lang-attribute` | P3 | encoded | epub:Req_epub33_x5_3_7_the_xml_lang_attribute | 5.3.7 The xml:lang attribute |
| `x5-4-the-package-element` | P3 | encoded | epub:Req_epub33_x5_4_the_package_element | 5.4 The package element |
| `x5-5-1-the-metadata-element` | P3 | encoded | epub:Req_epub33_x5_5_1_the_metadata_element | 5.5.1 The metadata element |
| `x5-5-2-metadata-values` | P3 | encoded | epub:Req_epub33_x5_5_2_metadata_values | 5.5.2 Metadata values |
| `x5-5-3-1-1-the-dc-identifier-element` | P3 | encoded | epub:Req_epub33_x5_5_3_1_1_the_dc_identifier_element | 5.5.3.1.1 The dc:identifier element |
| `x5-5-3-1-2-the-dc-title-element` | P3 | encoded | epub:Req_epub33_x5_5_3_1_2_the_dc_title_element | 5.5.3.1.2 The dc:title element |
| `x5-5-3-1-3-the-dc-language-element` | P3 | encoded | epub:Req_epub33_x5_5_3_1_3_the_dc_language_element | 5.5.3.1.3 The dc:language element |
| `x5-5-3-2-1-general-definition` | P3 | recorded |  | 5.5.3.2.1 General definition |
| `x5-5-3-2-2-the-dc-contributor-element` | P3 | recorded |  | 5.5.3.2.2 The dc:contributor element |
| `x5-5-3-2-3-the-dc-creator-element` | P3 | recorded |  | 5.5.3.2.3 The dc:creator element |
| `x5-5-3-2-4-the-dc-date-element` | P3 | encoded | epub:Req_epub33_x5_5_3_2_4_the_dc_date_element | 5.5.3.2.4 The dc:date element |
| `x5-5-3-2-5-the-dc-subject-element` | P3 | encoded | epub:Req_epub33_x5_5_3_2_5_the_dc_subject_element | 5.5.3.2.5 The dc:subject element |
| `x5-5-3-2-6-the-dc-type-element` | P3 | recorded |  | 5.5.3.2.6 The dc:type element |
| `x5-5-4-the-meta-element` | P3 | encoded | epub:Req_epub33_x5_5_4_the_meta_element | 5.5.4 The meta element |
| `x5-5-5-last-modified-date` | P3 | encoded | epub:Req_epub33_x5_5_5_last_modified_date | 5.5.5 Last modified date |
| `x5-5-6-the-link-element` | P3 | encoded | epub:Req_epub33_x5_5_6_the_link_element | 5.5.6 The link element |
| `x5-6-1-the-manifest-element` | P3 | encoded | epub:Req_epub33_x5_6_1_the_manifest_element | 5.6.1 The manifest element |
| `x5-6-2-the-item-element` | P3 | encoded | epub:Req_epub33_x5_6_2_the_item_element | 5.6.2 The item element |
| `x5-6-2-1-resource-properties` | P3 | encoded | epub:Req_epub33_x5_6_2_1_resource_properties | 5.6.2.1 Resource properties |
| `x5-6-2-2-examples` | P3 | recorded |  | 5.6.2.2 Examples |
| `x5-6-3-the-bindings-element-deprecated` | P3 | recorded |  | 5.6.3 The bindings element (deprecated) |
| `x5-7-1-the-spine-element` | P3 | encoded | epub:Req_epub33_x5_7_1_the_spine_element | 5.7.1 The spine element |
| `x5-7-2-the-itemref-element` | P3 | encoded | epub:Req_epub33_x5_7_2_the_itemref_element | 5.7.2 The itemref element |
| `x5-8-1-the-collection-element` | P3 | encoded | epub:Req_epub33_x5_8_1_the_collection_element | 5.8.1 The collection element |
| `x5-8-2-defining-collection-types-deprecated` | P3 | recorded |  | 5.8.2 Defining collection types (deprecated) |
| `x5-9-1-introduction` | P3 | recorded |  | 5.9.1 Introduction |
| `x5-9-2-support` | P3 | recorded |  | 5.9.2 Support |
| `x5-9-3-the-meta-element` | P3 | recorded |  | 5.9.3 The meta element |
| `x5-9-4-the-guide-element` | P3 | recorded |  | 5.9.4 The guide element |
| `x5-9-5-ncx` | P3 | recorded |  | 5.9.5 NCX |
| `x6-1-1-introduction` | P4 | recorded |  | 6.1.1 Introduction |
| `x6-1-2-xhtml-requirements` | P4 | encoded | epub:XhtmlContentDocument | 6.1.2 XHTML requirements |
| `x6-1-3-1-structural-semantics` | P4 | encoded | epub:Req_epub33_x6_1_3_1_structural_semantics | 6.1.3.1 Structural semantics |
| `x6-1-3-2-rdfa` | P4 | encoded | epub:Req_epub33_x6_1_3_2_rdfa | 6.1.3.2 RDFa |
| `x6-1-3-3-content-switching-deprecated` | P4 | recorded |  | 6.1.3.3 Content switching (deprecated) |
| `x6-1-3-4-the-epub-trigger-element-deprecated` | P4 | recorded |  | 6.1.3.4 The epub:trigger element (deprecated) |
| `x6-1-3-5-custom-attributes` | P4 | recorded |  | 6.1.3.5 Custom attributes |
| `x6-1-4-1-embedded-mathml` | P4 | encoded | epub:Req_epub33_x6_1_4_1_embedded_mathml | 6.1.4.1 Embedded MathML |
| `x6-1-4-2-embedded-svg` | P4 | recorded |  | 6.1.4.2 Embedded SVG |
| `x6-1-4-3-1-the-base-element` | P4 | recorded |  | 6.1.4.3.1 The base element |
| `x6-1-4-3-2-the-rp-element` | P4 | recorded |  | 6.1.4.3.2 The rp element |
| `x6-1-4-3-3-the-embed-element` | P4 | recorded |  | 6.1.4.3.3 The embed element |
| `x6-2-1-introduction` | P4 | recorded |  | 6.2.1 Introduction |
| `x6-2-2-svg-requirements` | P4 | encoded | epub:SvgContentDocument | 6.2.2 SVG requirements |
| `x6-2-3-restrictions-on-svg` | P4 | encoded | epub:Req_epub33_x6_2_3_restrictions_on_svg | 6.2.3 Restrictions on SVG |
| `x6-3-1-1-introduction` | P4 | recorded |  | 6.3.1.1 Introduction |
| `x6-3-1-2-css-requirements` | P4 | encoded | epub:StyleSheet | 6.3.1.2 CSS requirements |
| `x6-3-1-3-prefixed-properties` | P3 | recorded |  | 6.3.1.3 Prefixed properties |
| `x6-3-2-1-script-inclusion` | P4 | recorded |  | 6.3.2.1 Script inclusion |
| `x6-3-2-2-1-container-constrained-scripts` | P2 | encoded | epub:Req_epub33_x6_3_2_2_1_container_constrained_scripts | 6.3.2.2.1 Container-constrained scripts |
| `x6-3-2-2-2-spine-level-scripts` | P3 | recorded |  | 6.3.2.2.2 Spine-level scripts |
| `x6-3-2-3-event-model` | P4 | recorded |  | 6.3.2.3 Event model |
| `x6-3-2-4-scripting-accessibility` | P4 | recorded |  | 6.3.2.4 Scripting accessibility |
| `confreq-cd-scripted-flbk` | P4 | encoded | epub:Req_epub33_confreq_cd_scripted_flbk | 6.3.2.5 Scripting fallbacks |
| `x7-1-introduction` | P5 | recorded |  | 7.1 Introduction |
| `x7-2-navigation-document-requirements` | P5 | encoded | epub:NavigationDocument | 7.2 Navigation document requirements |
| `x7-3-the-nav-element-restrictions` | P5 | encoded | epub:Req_epub33_x7_3_the_nav_element_restrictions | 7.3 The nav element: restrictions |
| `x7-4-1-introduction` | P5 | recorded |  | 7.4.1 Introduction |
| `x7-4-2-the-toc-nav-element` | P5 | recorded |  | 7.4.2 The toc nav element |
| `x7-4-3-the-page-list-nav-element` | P5 | recorded |  | 7.4.3 The page-list nav element |
| `x7-4-4-the-landmarks-nav-element` | P5 | encoded | epub:Req_epub33_x7_4_4_the_landmarks_nav_element | 7.4.4 The landmarks nav element |
| `x7-4-5-other-nav-elements` | P5 | encoded | epub:Req_epub33_x7_4_5_other_nav_elements | 7.4.5 Other nav elements |
| `x7-5-using-in-the-spine` | P3 | recorded |  | 7.5 Using in the spine |
| `x8-1-introduction` | P6 | recorded |  | 8.1 Introduction |
| `x8-2-1-introduction` | P6 | recorded |  | 8.2.1 Introduction |
| `x8-2-2-1-layout` | P3 | encoded | epub:Req_epub33_x8_2_2_1_layout | 8.2.2.1 Layout |
| `x8-2-2-1-1-layout-overrides` | P3 | encoded | epub:Req_epub33_x8_2_2_1_1_layout_overrides | 8.2.2.1.1 Layout overrides |
| `x8-2-2-2-orientation` | P3 | encoded | epub:Req_epub33_x8_2_2_2_orientation | 8.2.2.2 Orientation |
| `x8-2-2-2-1-orientation-overrides` | P3 | encoded | epub:Req_epub33_x8_2_2_2_1_orientation_overrides | 8.2.2.2.1 Orientation overrides |
| `x8-2-2-3-synthetic-spreads` | P3 | encoded | epub:Req_epub33_x8_2_2_3_synthetic_spreads | 8.2.2.3 Synthetic spreads |
| `x8-2-2-3-1-synthetic-spread-overrides` | P3 | encoded | epub:Req_epub33_x8_2_2_3_1_synthetic_spread_overrides | 8.2.2.3.1 Synthetic spread overrides |
| `x8-2-2-4-spread-placement` | P3 | encoded | epub:Req_epub33_x8_2_2_4_spread_placement | 8.2.2.4 Spread placement |
| `x8-2-2-5-viewport-dimensions-deprecated` | P3 | recorded |  | 8.2.2.5 Viewport dimensions (deprecated) |
| `x8-2-2-6-content-document-dimensions` | P3 | encoded | epub:Req_epub33_x8_2_2_6_content_document_dimensions | 8.2.2.6 Content document dimensions |
| `x8-3-1-the-rendition-flow-property` | P6 | encoded | epub:Req_epub33_x8_3_1_the_rendition_flow_property | 8.3.1 The rendition:flow property |
| `x8-3-1-1-spine-overrides` | P3 | encoded | epub:Req_epub33_x8_3_1_1_spine_overrides | 8.3.1.1 Spine overrides |
| `x8-3-2-the-rendition-align-x-center-property` | P6 | encoded | epub:Req_epub33_x8_3_2_the_rendition_align_x_center_property | 8.3.2 The rendition:align-x-center property |
| `x9-1-introduction` | P7 | recorded |  | 9.1 Introduction |
| `x9-2-1-media-overlay-document-requirements` | P7 | encoded | epub:MediaOverlay | 9.2.1 Media overlay document requirements |
| `x9-2-2-1-the-smil-element` | P7 | encoded | epub:Req_epub33_x9_2_2_1_the_smil_element | 9.2.2.1 The smil element |
| `x9-2-2-2-the-head-element` | P7 | recorded |  | 9.2.2.2 The head element |
| `x9-2-2-3-the-metadata-element` | P3 | recorded |  | 9.2.2.3 The metadata element |
| `x9-2-2-4-the-body-element` | P7 | encoded | epub:Req_epub33_x9_2_2_4_the_body_element | 9.2.2.4 The body element |
| `x9-2-2-5-the-seq-element` | P7 | encoded | epub:Req_epub33_x9_2_2_5_the_seq_element | 9.2.2.5 The seq element |
| `x9-2-2-6-the-par-element` | P7 | encoded | epub:Req_epub33_x9_2_2_6_the_par_element | 9.2.2.6 The par element |
| `x9-2-2-7-the-text-element` | P7 | encoded | epub:Req_epub33_x9_2_2_7_the_text_element | 9.2.2.7 The text element |
| `x9-2-2-8-the-audio-element` | P7 | encoded | epub:Req_epub33_x9_2_2_8_the_audio_element | 9.2.2.8 The audio element |
| `x9-3-1-introduction` | P7 | recorded |  | 9.3.1 Introduction |
| `x9-3-2-1-overlay-structure` | P4 | encoded | epub:Req_epub33_x9_3_2_1_overlay_structure | 9.3.2.1 Overlay structure |
| `x9-3-2-2-referencing-document-fragments` | P4 | recorded |  | 9.3.2.2 Referencing document fragments |
| `x9-3-2-3-overlay-granularity` | P4 | recorded |  | 9.3.2.3 Overlay granularity |
| `x9-3-2-4-text-to-speech-rendering` | P4 | recorded |  | 9.3.2.4 Text-to-speech rendering |
| `x9-3-3-structural-semantics-in-overlays` | P7 | recorded |  | 9.3.3 Structural semantics in overlays |
| `x9-3-4-associating-style-information` | P7 | encoded | epub:Req_epub33_x9_3_4_associating_style_information | 9.3.4 Associating style information |
| `x9-3-5-1-including-media-overlays` | P7 | encoded | epub:Req_epub33_x9_3_5_1_including_media_overlays | 9.3.5.1 Including media overlays |
| `x9-3-5-2-overlays-package-metadata` | P3 | encoded | epub:Req_epub33_x9_3_5_2_overlays_package_metadata | 9.3.5.2 Overlays package metadata |
| `epub33:x9-4-1-skippability` | P7 | recorded |  | 9.4.1 Skippability |
| `epub33:x9-4-2-escapability` | P7 | recorded |  | 9.4.2 Escapability |
| `x9-5-navigation-document-overlays` | P5 | recorded |  | 9.5 Navigation document overlays |
| `x10-accessibility` | P1 | recorded |  | 10. Accessibility |
| `x11-1-overview` | P1 | recorded |  | 11.1 Overview |
| `x11-2-1-epub-specific-features` | P1 | recorded |  | 11.2.1 EPUB-specific features |
| `x11-3-recommendations` | P1 | recorded |  | 11.3 Recommendations |
| `a-1-under-implemented-features` | P1 | recorded |  | A.1 Under-implemented features |
| `a-2-deprecated-features` | P1 | recorded |  | A.2 Deprecated features |
| `b-allowed-external-identifiers` | P1 | recorded |  | B. Allowed external identifiers |
| `c-1-introduction` | P1 | recorded |  | C.1 Introduction |
| `c-2-the-epub-type-attribute` | P1 | recorded |  | C.2 The epub:type attribute |
| `d-1-1-introduction` | P3 | recorded |  | D.1.1 Introduction |
| `d-1-2-the-property-data-type` | P3 | recorded |  | D.1.2 The property data type |
| `d-1-3-default-vocabularies` | P3 | encoded | epub:Req_epub33_d_1_3_default_vocabularies | D.1.3 Default vocabularies |
| `d-1-4-the-prefix-attribute` | P3 | encoded | epub:Req_epub33_d_1_4_the_prefix_attribute | D.1.4 The prefix attribute |
| `d-1-5-reserved-prefixes` | P3 | recorded |  | D.1.5 Reserved prefixes |
| `d-2-property-field-definitions` | P3 | encoded | epub:Req_epub33_d_2_property_field_definitions | D.2 Property field definitions |
| `d-3-meta-properties-vocabulary` | P3 | encoded | epub:Req_epub33_d_3_meta_properties_vocabulary | D.3 Meta properties vocabulary |
| `d-3-1-alternate-script` | P3 | encoded | epub:Req_epub33_d_3_1_alternate_script | D.3.1 alternate-script |
| `d-3-2-authority` | P3 | recorded |  | D.3.2 authority |
| `d-3-3-belongs-to-collection` | P3 | recorded |  | D.3.3 belongs-to-collection |
| `d-3-4-collection-type` | P3 | recorded |  | D.3.4 collection-type |
| `d-3-5-display-seq` | P3 | recorded |  | D.3.5 display-seq |
| `d-3-6-file-as` | P3 | recorded |  | D.3.6 file-as |
| `d-3-7-group-position` | P3 | recorded |  | D.3.7 group-position |
| `d-3-8-identifier-type` | P3 | recorded |  | D.3.8 identifier-type |
| `d-3-9-meta-auth-deprecated` | P3 | recorded |  | D.3.9 meta-auth (deprecated) |
| `d-3-10-role` | P3 | recorded |  | D.3.10 role |
| `d-3-11-source-of` | P3 | recorded |  | D.3.11 source-of |
| `d-3-12-term` | P3 | recorded |  | D.3.12 term |
| `d-3-13-title-type` | P3 | recorded |  | D.3.13 title-type |
| `d-3-14-examples` | P3 | recorded |  | D.3.14 Examples |
| `d-4-1-1-alternate` | P3 | encoded | epub:Req_epub33_d_4_1_1_alternate | D.4.1.1 alternate |
| `d-4-1-2-marc21xml-record-deprecated` | P3 | recorded |  | D.4.1.2 marc21xml-record (deprecated) |
| `d-4-1-3-mods-record-deprecated` | P3 | recorded |  | D.4.1.3 mods-record (deprecated) |
| `d-4-1-4-onix-record-deprecated` | P3 | recorded |  | D.4.1.4 onix-record (deprecated) |
| `d-4-1-5-record` | P3 | encoded | epub:Req_epub33_d_4_1_5_record | D.4.1.5 record |
| `d-4-1-6-voicing` | P3 | encoded | epub:Req_epub33_d_4_1_6_voicing | D.4.1.6 voicing |
| `d-4-1-7-xml-signature-deprecated` | P2 | recorded |  | D.4.1.7 xml-signature (deprecated) |
| `d-4-1-8-xmp-record-deprecated` | P3 | recorded |  | D.4.1.8 xmp-record (deprecated) |
| `d-4-2-1-onix` | P3 | recorded |  | D.4.2.1 onix |
| `d-5-1-custom-rendering-properties` | P3 | recorded |  | D.5.1 Custom rendering properties |
| `d-6-1-cover-image` | P3 | recorded |  | D.6.1 cover-image |
| `d-6-2-mathml` | P3 | recorded |  | D.6.2 mathml |
| `d-6-3-nav` | P3 | recorded |  | D.6.3 nav |
| `d-6-4-remote-resources` | P3 | recorded |  | D.6.4 remote-resources |
| `d-6-5-scripted` | P3 | recorded |  | D.6.5 scripted |
| `d-6-6-svg` | P3 | encoded | epub:Req_epub33_d_6_6_svg | D.6.6 svg |
| `d-6-7-switch` | P3 | recorded |  | D.6.7 switch |
| `d-7-1-page-spread-left` | P3 | recorded |  | D.7.1 page-spread-left |
| `d-7-2-page-spread-right` | P3 | recorded |  | D.7.2 page-spread-right |
| `d-7-3-examples` | P3 | recorded |  | D.7.3 Examples |
| `d-8-1-active-class` | P3 | recorded |  | D.8.1 active-class |
| `d-8-2-duration` | P3 | encoded | epub:Req_epub33_d_8_2_duration | D.8.2 duration |
| `d-8-3-narrator` | P3 | recorded |  | D.8.3 narrator |
| `d-8-4-playback-active-class` | P3 | recorded |  | D.8.4 playback-active-class |
| `e-1-1-the-epub-text-orientation-property` | P3 | recorded |  | E.1.1 The -epub-text-orientation property |
| `e-1-2-the-epub-writing-mode-property` | P3 | recorded |  | E.1.2 The -epub-writing-mode property |
| `e-1-3-the-epub-text-combine-horizontal-and-epub-text-combine-properties` | P3 | recorded |  | E.1.3 The -epub-text-combine-horizontal and -epub-text-combine properties |
| `e-2-1-the-epub-hyphens-property` | P3 | recorded |  | E.2.1 The -epub-hyphens property |
| `e-2-2-the-epub-line-break-property` | P3 | recorded |  | E.2.2 The -epub-line-break property |
| `e-2-3-the-epub-text-align-last-property` | P3 | recorded |  | E.2.3 The -epub-text-align-last property |
| `e-2-4-the-epub-word-break-property` | P3 | recorded |  | E.2.4 The -epub-word-break property |
| `e-2-5-the-text-transform-property` | P3 | recorded |  | E.2.5 The text-transform property |
| `e-3-1-the-epub-text-emphasis-color-property` | P3 | recorded |  | E.3.1 The -epub-text-emphasis-color Property |
| `e-3-2-the-epub-text-emphasis-position-property` | P3 | recorded |  | E.3.2 The -epub-text-emphasis-position property |
| `e-3-3-the-epub-text-emphasis-style-property` | P3 | recorded |  | E.3.3 The -epub-text-emphasis-style property |
| `e-3-4-the-epub-text-underline-position-property` | P3 | recorded |  | E.3.4 The -epub-text-underline-position property |
| `f-1-introduction` | P6 | recorded |  | F.1 Introduction |
| `f-2-syntax` | P6 | encoded | epub:Req_epub33_f_2_syntax | F.2 Syntax |
| `g-1-package-document-schema` | P3 | recorded |  | G.1 Package document schema |
| `g-2-1-schema-for-container-xml` | P2 | recorded |  | G.2.1 Schema for container.xml |
| `g-2-2-schema-for-encryption-xml` | P2 | recorded |  | G.2.2 Schema for encryption.xml |
| `g-2-3-schema-for-signatures-xml` | P2 | recorded |  | G.2.3 Schema for signatures.xml |
| `g-3-media-overlays-schema` | P7 | recorded |  | G.3 Media overlays schema |
| `h-1-resources` | P1 | recorded |  | H.1 Resources |
| `h-2-scripting-contexts` | P4 | recorded |  | H.2 Scripting contexts |
| `h-3-packaged-epub` | P3 | recorded |  | H.3 Packaged EPUB |
| `h-4-clock-values` | P7 | recorded |  | H.4 Clock values |
| `i-1-the-application-oebps-package-xml-media-type` | P3 | recorded |  | I.1 The application/oebps-package+xml media type |
| `i-2-the-application-epub-zip-media-type` | P2 | recorded |  | I.2 The application/epub+zip media type |
| `j-1-terms-defined-by-this-specification` | P1 | recorded |  | J.1 Terms defined by this specification |
| `j-2-terms-defined-by-reference` | P1 | recorded |  | J.2 Terms defined by reference |
| `k-change-log` | P1 | recorded |  | K. Change log |
| `l-acknowledgements` | P1 | recorded |  | L. Acknowledgements |
| `m-1-normative-references` | P1 | recorded |  | M.1 Normative references |
| `m-2-informative-references` | P1 | recorded |  | M.2 Informative references |
| `rs33:abstract` | P8 | recorded |  | Abstract |
| `rs33:sotd` | P8 | recorded |  | Status of This Document |
| `rs33:table-of-contents` | P8 | recorded |  | Table of Contents |
| `rs33:x1-1-overview` | P8 | recorded |  | 1.1 Overview |
| `x1-2-terminology` | P8 | recorded |  | 1.2 Terminology |
| `x1-3-conformance` | P8 | recorded |  | 1.3 Conformance |
| `x1-4-1-relationship-to-html` | P8 | recorded |  | 1.4.1 Relationship to HTML |
| `x1-4-2-relationship-to-svg` | P8 | recorded |  | 1.4.2 Relationship to SVG |
| `x2-1-requirements` | P8 | encoded | epub:Req_rs33_x2_1_requirements | 2.1 Requirements |
| `x2-2-error-handling` | P8 | recorded |  | 2.2 Error handling |
| `x2-3-error-reporting` | P8 | recorded |  | 2.3 Error reporting |
| `x3-publication-resource-processing` | P8 | encoded | epub:Req_rs33_x3_publication_resource_processing | 3. Publication resource processing |
| `x3-1-core-media-types` | P8 | encoded | epub:CoreMediaType | 3.1 Core Media types |
| `x3-2-foreign-resources` | P8 | recorded |  | 3.2 Foreign resources |
| `x3-3-resource-locations` | P8 | recorded |  | 3.3 Resource locations |
| `x3-4-data-urls` | P8 | encoded | epub:Req_rs33_x3_4_data_urls | 3.4 Data URLs |
| `x3-5-file-urls` | P8 | encoded | epub:Req_rs33_x3_5_file_urls | 3.5 File URLs |
| `x3-6-xml-processing` | P8 | encoded | epub:XmlWellFormedness | 3.6 XML processing |
| `x3-7-internationalization` | P8 | encoded | epub:Req_rs33_x3_7_internationalization | 3.7 Internationalization |
| `x3-8-network-access` | P8 | recorded |  | 3.8 Network access |
| `x3-9-external-links` | P8 | recorded |  | 3.9 External links |
| `x4-open-container-format-ocf-processing` | P8 | encoded | epub:Req_rs33_x4_open_container_format_ocf_processing | 4. Open Container Format (OCF) processing |
| `x4-1-1-url-of-the-root-directory` | P8 | encoded | epub:Req_rs33_x4_1_1_url_of_the_root_directory | 4.1.1 URL of the root directory |
| `x4-1-2-file-names` | P8 | recorded |  | 4.1.2 File names |
| `x4-1-3-meta-inf-directory` | P8 | encoded | epub:Req_rs33_x4_1_3_meta_inf_directory | 4.1.3 META-INF directory |
| `x4-2-ocf-zip-container` | P8 | encoded | epub:EpubContainer | 4.2 OCF ZIP container |
| `x4-3-font-obfuscation` | P8 | recorded |  | 4.3 Font obfuscation |
| `x5-package-document-processing` | P8 | encoded | epub:Req_rs33_x5_package_document_processing | 5. Package document processing |
| `x5-1-base-direction` | P8 | encoded | epub:Req_rs33_x5_1_base_direction | 5.1 Base direction |
| `x5-2-unique-identifier` | P8 | recorded |  | 5.2 Unique identifier |
| `x5-3-metadata` | P8 | encoded | epub:Req_rs33_x5_3_metadata | 5.3 Metadata |
| `x5-4-manifest` | P8 | encoded | epub:Req_rs33_x5_4_manifest | 5.4 Manifest |
| `x5-5-spine` | P8 | encoded | epub:Req_rs33_x5_5_spine | 5.5 Spine |
| `x5-5-1-spine-overrides` | P8 | encoded | epub:Req_rs33_x5_5_1_spine_overrides | 5.5.1 Spine overrides |
| `x5-6-collections` | P8 | encoded | epub:Req_rs33_x5_6_collections | 5.6 Collections |
| `x5-7-legacy-features` | P8 | encoded | epub:Req_rs33_x5_7_legacy_features | 5.7 Legacy features |
| `rs33:x6-1-xhtml-content-documents` | P8 | encoded | epub:XhtmlContentDocument | 6.1 XHTML content documents |
| `x6-1-1-1-rdfa` | P8 | recorded |  | 6.1.1.1 RDFa |
| `x6-1-1-2-content-switching-deprecated` | P8 | recorded |  | 6.1.1.2 Content switching (deprecated) |
| `x6-1-1-3-the-epub-trigger-element-deprecated` | P8 | recorded |  | 6.1.1.3 The epub:trigger element (deprecated) |
| `x6-1-1-4-custom-attributes` | P8 | recorded |  | 6.1.1.4 Custom attributes |
| `x6-1-2-1-microdata` | P8 | recorded |  | 6.1.2.1 Microdata |
| `x6-1-2-2-mathml` | P8 | encoded | epub:Req_rs33_x6_1_2_2_mathml | 6.1.2.2 MathML |
| `x6-1-2-3-embedded-svg` | P8 | encoded | epub:Req_rs33_x6_1_2_3_embedded_svg | 6.1.2.3 Embedded SVG |
| `x6-1-2-3-1-embedded-svg-and-css` | P8 | encoded | epub:Req_rs33_x6_1_2_3_1_embedded_svg_and_css | 6.1.2.3.1 Embedded SVG and CSS |
| `x6-1-2-4-form-submission` | P8 | recorded |  | 6.1.2.4 Form submission |
| `rs33:x6-2-svg-content-documents` | P8 | encoded | epub:SvgContentDocument | 6.2 SVG content documents |
| `x6-3-cascading-style-sheets-css` | P8 | encoded | epub:Req_rs33_x6_3_cascading_style_sheets_css | 6.3 Cascading Style Sheets (CSS) |
| `x6-4-scripting` | P8 | encoded | epub:ScriptedContentDocument | 6.4 Scripting |
| `x6-4-1-local-storage` | P8 | recorded |  | 6.4.1 Local storage |
| `x6-4-2-event-model` | P8 | recorded |  | 6.4.2 Event model |
| `x6-4-3-security-considerations` | P8 | recorded |  | 6.4.3 Security considerations |
| `x7-navigation-document-processing` | P8 | encoded | epub:Req_rs33_x7_navigation_document_processing | 7. Navigation document processing |
| `x8-1-fixed-layout-documents` | P8 | encoded | epub:Req_rs33_x8_1_fixed_layout_documents | 8.1 Fixed-layout documents |
| `x8-1-1-1-the-rendition-layout-property` | P8 | encoded | epub:Req_rs33_x8_1_1_1_the_rendition_layout_property | 8.1.1.1 The rendition:layout property |
| `x8-1-1-2-the-rendition-orientation-property` | P8 | encoded | epub:Req_rs33_x8_1_1_2_the_rendition_orientation_property | 8.1.1.2 The rendition:orientation property |
| `x8-1-1-3-the-rendition-spread-property` | P8 | encoded | epub:Req_rs33_x8_1_1_3_the_rendition_spread_property | 8.1.1.3 The rendition:spread property |
| `x8-1-1-4-the-rendition-page-spread-properties` | P8 | encoded | epub:Req_rs33_x8_1_1_4_the_rendition_page_spread_properties | 8.1.1.4 The rendition:page-spread-* properties |
| `x8-1-2-initial-containing-block-dimensions` | P8 | encoded | epub:Req_rs33_x8_1_2_initial_containing_block_dimensions | 8.1.2 Initial containing block dimensions |
| `x8-1-3-viewport-rendering` | P8 | recorded |  | 8.1.3 Viewport rendering |
| `x8-2-1-the-rendition-flow-property` | P8 | encoded | epub:Req_rs33_x8_2_1_the_rendition_flow_property | 8.2.1 The rendition:flow property |
| `x8-2-2-the-rendition-align-x-center-property` | P8 | encoded | epub:Req_rs33_x8_2_2_the_rendition_align_x_center_property | 8.2.2 The rendition:align-x-center property |
| `x8-3-the-viewport-meta-tag` | P8 | encoded | epub:Req_rs33_x8_3_the_viewport_meta_tag | 8.3 The viewport meta tag |
| `x8-4-custom-properties` | P8 | recorded |  | 8.4 Custom properties |
| `x9-media-overlays-processing` | P8 | encoded | epub:Req_rs33_x9_media_overlays_processing | 9. Media overlays processing |
| `x9-1-loading-the-media-overlay` | P8 | encoded | epub:Req_rs33_x9_1_loading_the_media_overlay | 9.1 Loading the media overlay |
| `x9-2-1-timing-and-synchronization` | P8 | encoded | epub:Req_rs33_x9_2_1_timing_and_synchronization | 9.2.1 Timing and synchronization |
| `x9-2-2-rendering-audio` | P8 | encoded | epub:Req_rs33_x9_2_2_rendering_audio | 9.2.2 Rendering audio |
| `x9-2-3-rendering-epub-content-document-elements` | P8 | recorded |  | 9.2.3 Rendering EPUB content document elements |
| `x9-3-1-navigation` | P8 | encoded | epub:Req_rs33_x9_3_1_navigation | 9.3.1 Navigation |
| `x9-3-2-embedded-audio-and-video-deprecated` | P8 | recorded |  | 9.3.2 Embedded audio and video (deprecated) |
| `x9-3-3-text-to-speech` | P8 | recorded |  | 9.3.3 Text-to-speech |
| `rs33:x9-4-1-skippability` | P8 | encoded | epub:Req_rs33_rs33_x9_4_1_skippability | 9.4.1 Skippability |
| `rs33:x9-4-2-escapability` | P8 | encoded | epub:Req_rs33_rs33_x9_4_2_escapability | 9.4.2 Escapability |
| `x10-processing-structural-semantics` | P8 | encoded | epub:Req_rs33_x10_processing_structural_semantics | 10. Processing structural semantics |
| `x11-processing-property-values` | P8 | recorded |  | 11. Processing property values |
| `x12-backward-compatibility` | P8 | encoded | epub:Req_rs33_x12_backward_compatibility | 12. Backward compatibility |
| `x13-forward-compatibility` | P8 | recorded |  | 13. Forward compatibility |
| `x14-accessibility` | P8 | recorded |  | 14. Accessibility |
| `x15-1-overview` | P8 | recorded |  | 15.1 Overview |
| `x15-2-threat-model` | P8 | recorded |  | 15.2 Threat model |
| `x15-3-recommendations` | P8 | recorded |  | 15.3 Recommendations |
| `rs33:a-unsupported-features` | P8 | recorded |  | A. Unsupported features |
| `b-1-interface-definition` | P8 | recorded |  | B.1 Interface definition |
| `b-2-description` | P8 | encoded | epub:Req_rs33_b_2_description | B.2 Description |
| `b-3-properties` | P8 | recorded |  | B.3 Properties |
| `b-4-1-1-description` | P8 | encoded | epub:Req_rs33_b_4_1_1_description | B.4.1.1 Description |
| `b-4-1-2-features` | P8 | encoded | epub:Req_rs33_b_4_1_2_features | B.4.1.2 Features |
| `c-1-terms-defined-by-this-specification` | P8 | recorded |  | C.1 Terms defined by this specification |
| `c-2-terms-defined-by-reference` | P8 | recorded |  | C.2 Terms defined by reference |
| `d-change-log` | P8 | recorded |  | D. Change log |
| `e-acknowledgements` | P8 | recorded |  | E. Acknowledgements |
| `f-1-normative-references` | P8 | recorded |  | F.1 Normative references |
| `f-2-informative-references` | P8 | recorded |  | F.2 Informative references |
