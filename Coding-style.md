* Formatting options
   * For Eclipse, use the formatting options in [info/eclipse_formatter.xml](https://github.com/felixreimann/opt4j/blob/master/info/eclipse_formatter.xml). You can import them with Window->Preferences->Java->Code Style->Formatter->Import ... [eclipse_formatter.xml]
   * We recommend to automate this with Window->Preferences->Java->Editor->Save Actions
       * Format all lines
       * Organize Import
       * Additional actions
           * Convert control statement bodies to block
           * Remove unused imports
* Method visibility
   * methods are public if they should be used from another object (API)
   * methods are private if the handle an internal state of the object which must not be corrupted
   * all other methods are protected that the class could be extended