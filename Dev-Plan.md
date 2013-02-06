This is intended to be a living document that will be updated as things change.

Plan as of Jan 23.

## Post-Commit and Nightly Tests

1. Jenkins UI (Michal)

    Tweak the UI slightly to allow people to see the history of tests and to pack more information on each page.  This should allow developers to quickly access when tests are solid and when they have had intermittent failures historically.

2. Test Organization (Kevin and Michal)

    Organize nightly vs post-push tests directly in git (instead of with Jenkins variables).  This will allow developers to anticipate what tests are currently considered stable and run them locally.  Consider either using directory structure or config file.

3. Generate python stubs  (Tomas)

    This will allow the python to have stronger doc-strings and faster checking when parameters change.  This will also be a step towards building the backing R-curl API for the same set of tasks.  See `water.api.DocGen` for early work on that front.

4. Checking of param names (Matt)

   JSON and HTTP post params should have their values checked to adhere to conventions around case and reserved words.  This should happen as early as possible  
   **UPDATE 1/29**: GLM JSON return needs serious attention.  It is highly duplicative, decentralized, and does not adhere to conventions.  static checking on return JSON is blocked pending this.  static checking on arguments has been added.


4. Multi-Host EC2 Tests (Michal)

    Begin adding multi-host tests to the nightly backed by EC2.  This is the lowest priority of the above, but needs to happen eventually.  Strong progress on this front has already been made.

## Internal Code Clean Up

5.  Finish water.api work (Cyprien) 

    The api branch is almost entirely there, we just need to turn finish the last odd bits and cull the old ones.
    1. A 'delete' button for user keys
    2. Inspect page to match something closer to the old format.  In particular, needs to be rotated with the columns w/col info running across the top (altho col-compression info can hit the bottom maybe).
    3. Cloud page to match something closer to the old format
    4. rm -rf water.web
    5. Switch the api port `54323` to the old web port `54321`, update the tests.

6. Typed Values (Matt)

    Currently we have a small pile of heuristics to figure out what type is stored in a Key.  There are several ways in which these heuristics can be tricked and get in the way.  Switching to typed values will make everything less error prone and will in general clean up our automatic type handling in the web.
    **UPDATE 1/31**: Added a dynamic type registration system to keep a cloud wide mapping of types to ids.  This mapping is used for DTask and Iced serialization.

7. Fluid Value Arrays (Cliff)

    Currently .hex things are stored row major.  This makes slicing around with columns and algorithms that do this annoying.  We would like to move towards having columns be densely packed.  This will fit into future plans for data work including dynamically resizing columns, packing booleans more tightly, more efficient cutting and resizing of datastructures, and dynamically sizing of chunks.

8. Parameterizing chunk size (Cyprien and Kevin)  

    Currently chunk size is a large constant (1MB) this makes testing harder for Kevin.  Allowing this to be parameterized at start-up time will simplify finding boundaries conditions and will smooth the path to dynamic chunk sizing later.

9. Flexible Byte Code Weaving (TBD)

    Currently we only support dynamic weaving via classloader control.  This can fail in situations where we do not have control of `main` (deployment into existing stacks and junit based launched).  Changing out bytecode weaving to support classloader, vm agent, and static weaving maximizes the flexibility of our launching.

10. Support Netflix and Amex  (Everyone, more heavily Tomas and Jan)

    We will be having customer testing GLM and RF, we need to provide prompt fixes to the issues they identify.

## Documentation

1. Tutorial usability improvements (Michal)
2. GLM Tutorial (Michal)
3. Missing help strings (Jan and Tomas)

    Currently GLM and RF are missing almost all of their help strings.  This will be important documentation going forward.

4. Generate doc for all our pages (TBD)

    Currently we don't really have anything, but we do have embedded help strings (although they are not consistently filled out).  Similar to generating python stubs, we should generate basic documentation stubs.