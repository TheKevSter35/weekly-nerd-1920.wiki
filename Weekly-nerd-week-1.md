# CSS: the cascade, specificity, and inheritance 
_http://nicolasgallagher.com/css-cascade-specificity-inheritance/_

## What is the cascade?
Cascade is a mechanism for determining which styles should be applied to a given element, based on the rules that have cascaded down from various sources. 

Cascade takes importance, origin, Specificity, and source order of styles rules in account.

**Style sheets may have 3 different origins:**
* Author: specifies style sheets for a source document according to the conventions of the document language. For instance, in HTML, style sheets may be included in the document or linked externally.
* User: The user may be able to specify style information for a particular document. For example, the user may specify a file that contains a style sheet or the user agent may provide an interface that generates a user style sheet (or behaves as if it did
* User agent: User agent: Conforming user agents must apply a default style sheet (or behave as if they did). A user agent's default style sheet should present the elements of the document language in ways that satisfy general presentation expectations for the document language.

The CSS cascade assigns a weight to each style rule. When several rules apply, the one with the greatest weight takes precedence.

By default, rules in author style sheets have more weight than rules in user style sheets. However, for !important rules. All user and author rules have more weight than rules in the UA's default style sheet.
Finally, if declarations have the same importance, source, and specificity, sort them by the order they are specified in the CSS. The last declaration wins.

**Example**

`p{ color:red;}`

`.`

`..`

`.`

`p{ color:blue;}`

color: blue will be used instant of red

## What is specificity?

Specificity is a method of conflict resolution within the cascade.
Specificity is calculated in a very particular way, based on the values of 4 distinct categories.
1. style attribute in html (inline style)
1. ID(#)
1. Class , attribute selector [target] and 1 pseudo-class (::after)
1. element
Example:

If declarations have the same importance and source, sort them by selector specificity.

* p
* section li p (this is more specific)

## What is inheritance?
Inheritance is distinct from the cascade and involves the DOM tree. Inheritance is the process by which elements inherit the the values of properties from their ancestors in the DOM tree

## About !important
An !important declaration has a greater precedence than a normal declaration (see the previously mentioned cascade sorting logic), even declarations contained in an element’s style attribute.
