# Production deployment checklist

High volume traffic time to avoid: Working hours are the most popular. Per Matt: 8PM or a little earlier will be fine.

- [ ] Prep library with all pages and modules for easier introduction on current pages. 

## Iteration 1 ( updating for lighthouse )

- [x] Login to https://leanbiologix.com
- [x] Backup site.

### Image Migration
- [x] Time Estimation: 30 minutes

*** Individual Service page images can all be migrated with two exceptions:
"facility and asset management" can stay the same as prod
"project management" can stay the same as prod but make it less height

*** adjust the image on the projects page to make more performant.

### Back to top
- [x] Add back to top button

### Theme Customization Changes
- [x] Update color theme
- [x] Update default font to 'Lato'
- [x] Header CSS changes in Theme Options
- [x] QA Validation - Verify no issues with changes.

*** Footer Changes not needed for first iteration

### Theme Options
- [x] Enable 'Back to Top' button in theme options
- [x] Copy Custom CSS in theme options
- [x] Copy Add code to the < head > of your blog section in theme integrations.
- [x] QA Validation - Verify no issues with changes.

### Page updates
- [x] Update all images
- [x] QA Validation - Verify colors and fonts throughout site

### Service Pages
- [x] Add Blog carousel to service pages

## Iterations by Page (TBD)

Each page should have a rollout date set.  Each page will be saved into the account library for a smoother transition.  On each date the page will be rolled out to the site and verified. Pages can be done together if it is preferred. 
- [ ] Home
- [ ] About
- [ ] Services
- [ ] Supply Chain
- [ ] Packing and Labeling
- [ ] GxP
- [ ] Facility and Asset
- [ ] GMP
- [ ] Process
- [ ] Project
- [ ] Projects
- [ ] Careers
- [ ] IT BA
- [ ] PM
- [ ] Process Manager
- [ ] Contact


## White paper subscription (TBD)
### EMail OptIn
- [ ] Add OptIn module to Services pages.
- [ ] Update email opt in module with clients email information.



##Original custom CSS in theme options  

#footer-info { font-size: 12px; text-align: center; float: none; }
#footer-widgets .footer-widget .sub-menu { display: none; }

.lb-book-consult a {
	background-color: #8fbf3d;
	padding: 4px;
}
.lb-book-consult a:hover { color: #0f75bc !important; }

#lb-projects-page .et_pb_post .post-meta { display: none; }

.wdform-required { color: red; }

.et_pb_post .post-meta a { font-style: italic; }
.et_pb_post .post-meta a:hover { text-decoration: underline; }
#left-area .post-meta { display: none; }
.tagcloud a { color: #000000 !important; }

.form_maker_widget .fm-form .wdform-label,
.form_maker_widget .wdform-required { font-size: 70%; }
.form_maker_widget .fm-form-container.fm-theme1 .fm-form input[type="text"] { height: 30px; }
.form_maker_widget .fm-form .wdform-field:not([type="type_hidden"]) { padding: 3px 10px 3px 0px; }
.form_maker_widget .fm-form-container.fm-theme1 .fm-form .button-submit { background: #8cc63f; color: #ffffff; text-transform: uppercase; border: none; }
.form_maker_widget .fm-header-title { color: #105686; font-size: 18px !important; font-weight: bold; }
.form_maker_widget .fm-form .fm-header-bg { padding: 10px 0; }

.widget_archive a { color: #0f75bc !important; }
.widget_archive a:hover { color: #000000 !important; }

.et_pb_bg_layout_dark .et_pb_slide_description { text-shadow: none; }
.et_pb_bg_layout_dark h4 {
	color: #0F75BC !important;
	font-size: 22px !important; 
	font-weight: normal;
    line-height: 140%;
}

@media (min-width: 981px) { .lb-book-consult { float: right; } }
@media (max-width: 980px) {	.lb-book-consult { text-align: center; margin-top: 6px; margin-bottom: 10px; } }

.et_pb_text ul { padding-top: 10px; padding-left: 2.5rem; }
.et_pb_widget { float: none; }
.et_pb_widget a { color: #ffffff; }
.et_pb_widget a:hover { color: #8cc63f; }
.et_pb_gutters3.et_pb_footer_columns3 .footer-widget .fwidget { margin-bottom: 0; }
/* Set the Divi Mobile Nav to Fixed on scroll */
@media (max-width: 980px) {
.et_non_fixed_nav.et_transparent_nav #main-header, .et_non_fixed_nav.et_transparent_nav #top-header, .et_fixed_nav #main-header, .et_fixed_nav #top-header {
    position: fixed;
}
}
.et_mobile_menu {
    overflow: scroll !important;
    max-height: 83vh;
}
/* Add the word MENU after the mobile nav hamburger icon */
.mobile_menu_bar:after {
    content: 'MENU';
    bottom: 10px;
    left: 10%;
    position: relative !important;
    color: #FFF;
}
/* Change the hamburger icon to an X when opened */
.mobile_nav.opened .mobile_menu_bar:before {
    content: '4d';
}

ul ul {
    list-style-type: circle !important;
}