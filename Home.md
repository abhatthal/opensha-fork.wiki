<head>
  <style>
    /**
     * https://scouthtml.com/how-to-code-a-download-button-in-html/
     * https://www.w3schools.com/css/css3_shadows_box.asp
     * https://stackoverflow.com/a/46452396
     */
    
    a.download-button {
      padding: 10px 20px;
      background-color: #4CAF50;
      color: white;
      border: none;
      text-decoration: none;
      cursor: pointer;
      border-radius: 5px;
      box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2), 0 6px 20px 0 rgba(0, 0, 0, 0.19);
    }
    
    a.download-button:hover {
      text-decoration: none;
      background-color: #419545;
    }
    
    a:hover { text-shadow: -0.06ex 0 0 currentColor, 0.06ex 0 0 currentColor; }
    
    @supports (-webkit-text-stroke-width: 0.04ex) { /* 2017+, mobile 2022+ */
      a:hover { text-shadow: -0.03ex 0 0 currentColor, 0.03ex 0 0 currentColor;
               -webkit-text-stroke-width: 0.04ex; }
    }
    </style>
</head>
# OpenSHA is an open-source, Java-based platform for conducting Seismic Hazard Analysis (SHA)

As an object-oriented framework, OpenSHA can accomodate arbitrarily complex (e.g., physics based) earthquake rupture forecasts (ERFs), ground-motion models, and engineering-response models, which narrows the gap between cutting-edge geophysics and state-of-the-art hazard and risk evaluations.

<a class="download-button" href="https://www.google.com">Download</a>

## Getting Started

* [Learn the basics](Overview): Overview of SHA and model components
* [Try an application](Applications): Download a Java desktop application
* [Follow a tutorial](Tutorials): Follow a tutorial to learn how to use our applications
* [Get the source](Developers): Get the OpenSHA source code and contribute to the project
* [Project Goals](Goals): Learn about our near-term goals and see what types of problems we are trying to solve

## About

Like many open-source projects (see [license](License-Disclaimer)), OpenSHA is a [work in progress](Goals). Over twenty years in development, the project has been touched by [numerous](Contributors) scientists, developers, and technical experts in the fields of seismology, computer science, and earthquake engineering.

Although primarily focused on California at inception, OpenSHA is now seeing broader, national use via incorporation in the National Sesmic Hazard Mapping (NSHMP) at the USGS, and it is receiving global exposure via the GEM project.

Much of the development of OpenSHA would not have been possible without dedicated financial support of various [sponsors](Sponsors).

## Contact Us

Please let us know if you encounter any problems with this website, have suggestions for improving it, or would like to suggest or contribute additional content (e.g., tutorials, publications). You can reach the primary developers via e-mail at:

* Ned Field: field `at` usgs `dot` gov
* Kevin Milner: kmilner `at` usgs `dot` gov
* Akash Bhatthal: bhatthal `at` usc `dot` edu

If you are having technical issues with software or have questions specifically relating to the OpenSHA codebase, please see the [developer resources page](Developers). If you encounter an issue with our applications, submit a [ticket here](https://github.com/opensha/opensha/issues).

## Accessibility

If you have trouble viewing content on this website, you may try viewing the content on the [Opensha Wiki](https://github.com/opensha/opensha/wiki) instead. This website is a mirror of that wiki page, which may be more accessible. Please [contact us](#contact-us) if we can assist in any way.
