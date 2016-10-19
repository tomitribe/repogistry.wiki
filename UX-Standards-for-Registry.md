= Technologies Used

* Pug (http://jade-lang.com/)
* SASS (http://sass-lang.com/)
* Zurb Foundation (http://foundation.zurb.com/)
* Typescript (https://www.typescriptlang.org/)
* Angular1.x (https://angularjs.org/)
* Gulp (http://gulpjs.com/)
* Arquillian/Graphene for the E2E testing

== Pug

Pug is an html template engine. Basically is makes html development much cleaner and simpler. You don't need to worry about closing tags. Your final html product will contain valid html struct guaranteed by the tool.

== SASS

SASS is the CSS version of Pug. There is no element too hard to be queried. You can create powerful css queries with a few lines of code instead of several blocks.

== Zurb Foundation

Zurb Foundation is a CSS framework developed with SASS, so it's very easy to include it in our sass structure. The file above uses it to change the style of the html buttons that are wrapped by an tribe-app tag in our application. In the example above, we import the foundation framework and call the sass mixin for those buttons. The good thing about using it along with SASS is that the final compiled CSS file will only include the styles that we actually use.

== Typescript

Typescript is the language created by Microsoft. It provides features that Java developers are very comfortable with like "annotations", but in the javascript world. Typescript ends up transpiled (source code to source code) into a well-formatted Javascript code; So, nothing new is required at the client side. This is the language used by Angular2 (Possibly the next javascript framework used by the applications).

IMPORTANT: don't use typescript function syntax on angular components as a good practise:

[source,javascript]
----
// DON'T
angular.something(...., ['injection1', 'injection2', (injection1, injection2) => {
    // ...
}]);
----

Where this syntax will transpile and work, it will also define an implicit variable outside the scope of the component (`_this = this` typically) and typescript will propagate this `this` value in the function scope making the actual javascript `this` corrupted leading to potentially some misbehaviors if you rely on controllers/components to share values. Instead use standard javascript `function` there:

[source,javascript]
----
// DO
angular.something(...., ['injection1', 'injection2', function (injection1, injection2) {
    // ...
}]);
----

== Gulp

Gulp is the tool that compiles all the above into a deliverable product. The final product is a very clean, debuggable and fast html/js/css code.

== CSS guide lines

* avoid using tag id
* avoid creating unnecessary css classes. you can query elements without polluting the html document.

.Bad
[source,html]
----
    <table class="table">
        <tbody>
        <tr ng-if="endpoint.metadata.status.type">
            <td class="col-sm-3">Service status</td>
            <td class="col-sm-9">{{ endpoint.metadata.status.type }}</td>
        </tr>
        <tr ng-if="endpoint.metadata.apiVersions.length > 0">
            <td class="col-sm-3">API Versions</td>
            <td class="col-sm-9">
                <span ng-repeat="apiVersion in endpoint.metadata.apiVersions">{{ apiVersion }}<br ng-show=" ! $last "/></span>
            </td>
        </tr>
        <tr ng-if="endpoint.mime.consumes.length > 0">
            <td>Request formats</td>
            <td class="col-sm-9"><span ng-repeat="format in endpoint.mime.consumes">{{ format }}<br ng-show=" ! $last "/></span></td>
        </tr>
----

.Better
[source,html]
----
    <table>
        <tbody>
        <tr ng-if="endpoint.metadata.status.type">
            <td>Service status</td>
            <td>{{ endpoint.metadata.status.type }}</td>
        </tr>
        <tr ng-if="endpoint.metadata.apiVersions.length > 0">
            <td>API Versions</td>
            <td>
                <span ng-repeat="apiVersion in endpoint.metadata.apiVersions">{{ apiVersion }}<br ng-show=" ! $last "/></span>
            </td>
        </tr>
        <tr ng-if="endpoint.mime.consumes.length > 0">
            <td>Request formats</td>
            <td><span ng-repeat="format in endpoint.mime.consumes">{{ format }}<br ng-show=" ! $last "/></span></td>
        </tr>
----

== Testing


If you write a pure javascript test cause you needed some javascript logic (compute a password strength for instance) you can use karma, jasmine or any js technology while it is wired in the build but if your js logic is only wiring some button/GUI elements to a REST call ensure to test against actual endpoints. Current practise is to use Arquillian (CukeSpace flavor) and Graphene (Selenium) for the GUI:


[source,java]
----
@Glues(Steps.class) // shared elements reusable in all tests
@RunWith(CukeSpace.class)
@App(Console.Default.class)
public class KeystoresTest {
    @Drone
    private WebDriver driver;

    @ArquillianResource
    private URL url;

    // ... cut for the wiki

    @FindBy(css = "*[ng-repeat='item in keystores | orderBy:name'] > td")
    private Collection<WebElement> keystores;

    @FindBy(css = "tr[ng-repeat='item in keystoreItems | filter:searchText | orderBy:predicate:reverse']")
    private Collection<WebElement> items;

    @FindBy(css = "button[ng-click='yesClick()']")
    private WebElement confirmKeystore;

    @FindBy(css = "*[app-keystore-key-create-action]")
    private WebElement addKeystoreEntryButton;

    @FindBy(css = "div[ng-click=\"openWindow('symmetric')\"]")
    private WebElement addSymmetricButton;

    @FindBy(css = "*[ng-model='key.algorithm']")
    private WebElement secretAlgorithm;

    @FindBy(css = "*[ng-model='key.keyId']")
    private WebElement secretKeyId;

    @FindBy(css = "*[ng-model='key.secret']")
    private WebElement secretSecret;

    @FindBy(css = "button[ng-click='create()']")
    private WebElement secretCreate;

    @FindBy(css = "button[ng-click='close()']")
    private WebElement closeButton;

    @FindBy(css = "i[ng-click='showEntry(item)']")
    private WebElement showSecret;

    @FindBy(css = "i[app-ng-click-confirm='removeEntry(item)']")
    private WebElement deleteSecret;

    @FindBy(css = "div.app-keystore-show-entry code")
    private WebElement secretValue;

    @After
    public void i_dont_have_any_keystores() throws Throwable {
        final WebClient client = WebClient.create(
                url.toExternalForm() + ManagementApplication.class.getAnnotation(ApplicationPath.class).value() + "/keystore-registry",
                singletonList(new JohnzonProvider<>()), "tomee", "tomee", null);
        for (final KeyStoreRegistryResource.Descriptor descriptor : client
                .accept(MediaType.APPLICATION_JSON_TYPE)
                .getCollection(KeyStoreRegistryResource.Descriptor.class)) {
            assertEquals(
                    Response.Status.NO_CONTENT.getStatusCode(),
                    client.path("{alias}", descriptor.getAlias())
                            .accept(MediaType.APPLICATION_JSON_TYPE)
                            .type(MediaType.APPLICATION_JSON_TYPE)
                            .delete()
                            .getStatus());
            client.reset();
        }
        final Collection<? extends KeyStoreRegistryResource.Descriptor> descriptors = client
                .accept(MediaType.APPLICATION_JSON_TYPE)
                .getCollection(KeyStoreRegistryResource.Descriptor.class);
        assertTrue(descriptors.toString(), descriptors.isEmpty());
    }

    @When("^I add a secret \"([^\"]*)\" with value \"([^\"]*)\" with algorithm \"([^\"]*)\"$")
    public void i_add_a_secret_with_value_with_algorithm(final String secretAlias, final String secret, final String algo) throws Throwable {
        new Select(waitUntilElementIsPresent(secretAlgorithm)).selectByValue(algo);
        waitUntilElementIsPresent(secretKeyId).sendKeys(secretAlias);
        waitUntilElementIsPresent(secretSecret).sendKeys(secret);
        waitUntilElementIsPresent(secretCreate).click();
    }

    @Then("^I should see no more secret$")
    public void i_should_see_no_more_secret() {
        new JUnitPredicate(driver) {
            @Override
            protected void asserts() {
                assertTrue(Join.join("\n -> ", new Join.NameCallback<WebElement>() {
                    @Override
                    public String getName(final WebElement webElement) {
                        return text(webElement);
                    }
                }), items.isEmpty());
            }
        };
    }

    // ... removed for the wiki
}

----

[source,gherkin]
----
Feature: Tribestream :: Console :: Keystores

  Background:
    Given I am logged as "tomee" with password "tomee"

  Scenario: Keystores files can get secrets
  """
  /keystore
  ===============
  This page allows to add secrets to keystores
  """
    Given I go on "/keystore" page
    When I create "keystores/secrets.jceks" keystore with alias "My Secrets" and password "secrets_password"
    And I click on add entry button
    And I select "symmetric" entry type
    And I add a secret "new-secret" with value "the secret value" with algorithm "HmacSHA256"
    Then I should see the following secrets:
      | new-secret | HmacSHA256 | the secret value |

  Scenario: Keystores secrets can be deleted
  """
  /keystore
  ===============
  This page allows to remove secrets from keystores
  """
    Given I go on "/keystore" page
    When I create "keystores/temp-secrets.jceks" keystore with alias "My Temp Secrets" and password "secrets_password"
    And I click on add entry button
    And I select "symmetric" entry type
    And I add a secret "new-secret" with value "the secret value" with algorithm "HmacSHA256"
    And I delete "new-secret" secret
    Then I should see no more secret
----

As a good practice never match a too complicated DOM tree (div > div > td > tr) but always ensure to match elements as directly as possible either matching angular bindings/actions or a class on the element if easier. This will make the test less fragile when modifying the DOM.

IMPORTANT: always test your screens. A screen not tested shouldn't appear on the GUI at all!