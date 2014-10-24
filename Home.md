## The Recipe System

The recipe system is an execution environment for automatic data processing derived from the Gemini Python Package, created by Gemini Observatory and released under the BSD License at ADASS 2013 and available at the Gemini Observatory Website.  This version, *The Recipe System*, or *Novem Recipe System* contains modifications created by Novem LLC, and does not include the Gemini and Astronomy specific Astrodata Configuration Packages. It is being modified to be able to execute this package and thus maintain compatibility with the Gemini Recipe System.

Novem LLC is a software engineering consultancy specializing in automated data processing, dedicated to using open source software, python, C, and C++ for data reduction and HTML5/Javascript for monitor and control interfaces, to build automatic data reduction pipelines.

## Development

The recipe system is a stand alone system designed to allow all instrument- or institution-specific code to be isolated in a separate configuration package the recipe system can discover via naming conventions and appearance on the RECIPEPATH, ADCONFIGPATH or the PYTHONPATH. The recipe system had a light but concrete dependency on the AstroData type, also developed at Gemini Observatory. The dependency is removed but the AstroData class itself is still present in the package. Moving this to the configuration space is a near term priority, to be replaced in the infrastructure with GeneralData which support other types of data containers. The containers themselves will appear in packages rather than in the recipe system. 

## Related

* [[ NOTABLE CHANGES ]]