Class Variables Sequence
------------------------

1. constants
2. global config
3. custom attributes

Methods Sequence
----------------

| Nr. | Attributes | Pattern                   | Comment     |
|-----|------------|---------------------------|-------------|
| 1.  | abstract   | `*`                       | child            |
| 2.  |            | `__construct`             | construct            |
| 3.  |            | `__destruct`              | construct            |
| 4.  |            | `__clone`                 | construct            |
| 5.  |            | `set` `__set`             | fill            |
| 6.  |            | `get` `__get`             | fill            |
| 7.  |            | `__isset`                 | fill            |
| 8.  |            | `__unset`                 | fill            |
| 9.  |            | `set*` `get*`             | fill           |
| 11. |            | `*`                       | __class logic__ |
| 12. |            | `__call`                  | class logic |
| 13. |            | `__invoke`                | class logic |
| 14. |            | `__sleep`                 | class logic |
| 15. |            | `__wakeup`                | class logic |
| 16. |            | `to*`                     | to          |
| 17. |            | `__toString`              | to          |
| 18. | static     | `*`                       | __class logic__ |
| 19. | static     | `__callStatic`            | class logic |
| 10. |            | `is*`                     | is & assert |
| 20. |            | `assertIs*` `assertIsNot` | is & assert |
| 21. | static     | `is*`                     | is & assert |
| 22. | static     | `assertIs*` `assertIsNot` | is & assert |
| 23. | static     | `__set_state`             | debug       |
| 24. |            | `__debugInfo`             | debug       |

PhpStorm Code Style
-------------------

    <code_scheme name="MAP-Settings">
      <option name="OTHER_INDENT_OPTIONS">
        <value>
          <option name="INDENT_SIZE" value="2" />
          <option name="CONTINUATION_INDENT_SIZE" value="8" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="false" />
          <option name="LABEL_INDENT_SIZE" value="0" />
          <option name="LABEL_INDENT_ABSOLUTE" value="false" />
          <option name="USE_RELATIVE_INDENTS" value="false" />
        </value>
      </option>
      <PHPCodeStyleSettings>
        <option name="ALIGN_KEY_VALUE_PAIRS" value="true" />
        <option name="ALIGN_PHPDOC_PARAM_NAMES" value="true" />
        <option name="ALIGN_PHPDOC_COMMENTS" value="true" />
        <option name="ALIGN_ASSIGNMENTS" value="true" />
        <option name="CONCAT_SPACES" value="false" />
        <option name="PHPDOC_BLANK_LINE_BEFORE_TAGS" value="true" />
        <option name="PHPDOC_WRAP_LONG_LINES" value="true" />
        <option name="LOWER_CASE_BOOLEAN_CONST" value="true" />
        <option name="LOWER_CASE_NULL_CONST" value="true" />
        <option name="KEEP_RPAREN_AND_LBRACE_ON_ONE_LINE" value="true" />
        <option name="ALIGN_CLASS_CONSTANTS" value="true" />
        <option name="SPACE_BEFORE_CLOSURE_LEFT_PARENTHESIS" value="false" />
      </PHPCodeStyleSettings>
      <XML>
        <option name="XML_LEGACY_SETTINGS_IMPORTED" value="true" />
      </XML>
      <codeStyleSettings language="Blade">
        <indentOptions>
          <option name="INDENT_SIZE" value="2" />
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="CSS">
        <indentOptions>
          <option name="INDENT_SIZE" value="2" />
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="CoffeeScript">
        <indentOptions>
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="Gherkin">
        <indentOptions>
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="HAML">
        <indentOptions>
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="HTML">
        <indentOptions>
          <option name="INDENT_SIZE" value="2" />
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="JSON">
        <indentOptions>
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="JavaScript">
        <indentOptions>
          <option name="INDENT_SIZE" value="2" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="LESS">
        <indentOptions>
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="PHP">
        <option name="LINE_COMMENT_AT_FIRST_COLUMN" value="false" />
        <option name="KEEP_FIRST_COLUMN_COMMENT" value="false" />
        <option name="KEEP_CONTROL_STATEMENT_IN_ONE_LINE" value="false" />
        <option name="KEEP_BLANK_LINES_IN_DECLARATIONS" value="1" />
        <option name="KEEP_BLANK_LINES_IN_CODE" value="1" />
        <option name="KEEP_BLANK_LINES_BEFORE_RBRACE" value="1" />
        <option name="BLANK_LINES_AFTER_PACKAGE" value="1" />
        <option name="BLANK_LINES_AROUND_FIELD" value="1" />
        <option name="BLANK_LINES_AFTER_CLASS_HEADER" value="1" />
        <option name="CLASS_BRACE_STYLE" value="1" />
        <option name="METHOD_BRACE_STYLE" value="1" />
        <option name="ELSE_ON_NEW_LINE" value="true" />
        <option name="WHILE_ON_NEW_LINE" value="true" />
        <option name="CATCH_ON_NEW_LINE" value="true" />
        <option name="FINALLY_ON_NEW_LINE" value="true" />
        <option name="SPECIAL_ELSE_IF_TREATMENT" value="true" />
        <option name="ALIGN_MULTILINE_PARAMETERS" value="false" />
        <option name="ALIGN_MULTILINE_FOR" value="false" />
        <option name="ALIGN_GROUP_FIELD_DECLARATIONS" value="true" />
        <option name="SPACE_AFTER_TYPE_CAST" value="true" />
        <option name="CALL_PARAMETERS_WRAP" value="5" />
        <option name="CALL_PARAMETERS_LPAREN_ON_NEXT_LINE" value="true" />
        <option name="CALL_PARAMETERS_RPAREN_ON_NEXT_LINE" value="true" />
        <option name="METHOD_PARAMETERS_WRAP" value="5" />
        <option name="METHOD_PARAMETERS_LPAREN_ON_NEXT_LINE" value="true" />
        <option name="METHOD_PARAMETERS_RPAREN_ON_NEXT_LINE" value="true" />
        <option name="METHOD_CALL_CHAIN_WRAP" value="5" />
        <option name="BINARY_OPERATION_WRAP" value="5" />
        <option name="BINARY_OPERATION_SIGN_ON_NEXT_LINE" value="true" />
        <option name="TERNARY_OPERATION_WRAP" value="1" />
        <option name="TERNARY_OPERATION_SIGNS_ON_NEXT_LINE" value="true" />
        <option name="FOR_STATEMENT_WRAP" value="5" />
        <option name="FOR_STATEMENT_LPAREN_ON_NEXT_LINE" value="true" />
        <option name="FOR_STATEMENT_RPAREN_ON_NEXT_LINE" value="true" />
        <option name="ARRAY_INITIALIZER_WRAP" value="5" />
        <option name="ARRAY_INITIALIZER_LBRACE_ON_NEXT_LINE" value="true" />
        <option name="ARRAY_INITIALIZER_RBRACE_ON_NEXT_LINE" value="true" />
        <option name="IF_BRACE_FORCE" value="3" />
        <option name="DOWHILE_BRACE_FORCE" value="3" />
        <option name="WHILE_BRACE_FORCE" value="3" />
        <option name="FOR_BRACE_FORCE" value="3" />
        <indentOptions>
          <option name="INDENT_SIZE" value="2" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
        <arrangement>
          <groups>
            <group>
              <type>GETTERS_AND_SETTERS</type>
              <order>KEEP</order>
            </group>
            <group>
              <type>OVERRIDDEN_METHODS</type>
              <order>BY_NAME</order>
            </group>
          </groups>
        </arrangement>
      </codeStyleSettings>
      <codeStyleSettings language="SASS">
        <indentOptions>
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="SCSS">
        <indentOptions>
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="Twig">
        <indentOptions>
          <option name="INDENT_SIZE" value="2" />
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="TypeScript">
        <indentOptions>
          <option name="INDENT_SIZE" value="2" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
      <codeStyleSettings language="XML">
        <indentOptions>
          <option name="INDENT_SIZE" value="2" />
          <option name="CONTINUATION_INDENT_SIZE" value="4" />
          <option name="TAB_SIZE" value="2" />
          <option name="USE_TAB_CHARACTER" value="true" />
          <option name="SMART_TABS" value="true" />
        </indentOptions>
      </codeStyleSettings>
    </code_scheme>