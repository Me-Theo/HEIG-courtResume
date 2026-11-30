# Inversion et injection de dépendances
### Inversion des dépendances
SOLID
- Single responsibility principle
- Open/closed principle
- Liskov substitution principle
- Interface segregation principle
- Dependency inversion principle (DIP) : le principe d'inversion des dépendances

###### Dépendance direct
```java
// sub (bas niveaux)
class ConsoleLogger {
    void log(String message) {
        System.out.println(message);
    }
}

// haut niveaux
class Application {

    // gros dépendence 🥀🥀🥀🥀🥀
    private final ConsoleLogger logger = new ConsoleLogger();

    void performOperation() {
        logger.log("Performing an operation");
    }
}
```
couplage fort
![alt text](image-2.png)

###### Le principe d'inversion des dépendances
en gros:
- hight level de dépend pas du low-level (abstraction)
- abstartion dépend pas des detail

```java
// passe par une interface
interface Logger {
    void log(String message);
}

class ConsoleLogger implements Logger {
    public void log(String message) { ... }
}

class Application {
    // happy parceque passe par une interface
    private final Logger logger;

    Application(Logger logger) {
        this.logger = logger;
    }
}
```
**inversion** : en gros, bah App definit ses besoin et les rest s'adapate → couplage faible
![alt text](image-3.png)
### injection de dépendances
![alt text](image-4.png)
```java
class Application {
    private final Logger logger;

    Application(Logger logger) {
        this.logger = logger;
    }

    void performOperation() {
        logger.log("Performing an operation");
    }

    // (version setter)
    void setLogger(Logger logger) {
        this.logger = logger;
    }
}
// L'injecteur
var app = new Application(new ConsoleLogger());
app.performOperation();

// (version setter)
var app = new Application();
app.setLogger(new ConsoleLogger());
```

**L'injection par le conteneur**
```java
@ApplicationScoped
public class ConsoleLogger implements Logger {
    public void log(String message) { ... }
}

@ApplicationScoped
public class Application {
    @Inject
    Logger logger;

    public void performOperation() {
        logger.log("Performing an operation");
    }
}
```
- `@ApplicationScoped` confie le client et le service au conteneur.
- `@Inject` désigne la dépendance à fournir.
- Le conteneur joue l'injecteur : il crée les objets et les relie. Personne n'écrit `new`.

defaut = constructor
![alt text](image-5.png)

#### L'inversion de contrôle
en gros, l'idée c'est que maintenant, c'est le conteneur qui appelle le code
![alt text](image-6.png)

**formes d'inversion de controle** :
- Creation : conteneur crée nos object et gère les dépendance
- Appels : contneur appel les methodes suivant une REQ
- Cycle de vie : conteneur décide gère le life-time des objets

en gros, le conteneur gère la vie de nos object et nos dépendance

![alt text](image-7.png)

#### Jakarta CDI
- **Jakarta Dependency Injection** définit les annotations de base, dont @Inject.
- **Jakarta Contexts and Dependency Injection** (CDI) définit le conteneur : ce qu'il crée, quand, et comment il l'injecte.
- **Weld** implémente CDI. Helidon l'embarque.

![alt text](image-8.png)
#### bean
c'est un objet que le conteneur crée, inject et détruit
- Une annotation comme `@ApplicationScoped` fait d'une classe un bean.
- Le conteneur injecte un bean partout où `@Inject` demande l'un de ses types : sa classe, ses interfaces.
- Un bean CDI n'est pas un JavaBean, qui est une classe avec getters et setters.

```java
@ApplicationScoped
public class ReservationService {
    @Inject Mailer mailer;                  // champ
    private final PaymentGateway gateway;
    private Statistics statistics;
    @Inject                                 // constructeur
    public ReservationService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    @Inject                                 // méthode
    void setStatistics(Statistics statistics) {
        this.statistics = statistics;
    }
}
```
*(préférer constructor)*
###### Scope
![alt text](image-9.png)
###### choix du scope
`@ApplicationScoped` (si dois être vie toute l'app, c'est un singloton) → `@RequestScoped` (si just utiliser pour une REQ) → `Dependent` (objet que personne d'autre partage)

`@ApplicationScoped` est utiliser par plusieur thread faut géré la concurence

###### Callback
```java
ApplicationScoped
public class SmtpMailer implements Mailer {
    @Inject @Named("sender") String sender;
    public SmtpMailer() {
        System.out.println("Created, sender = " + sender);
    }
    @PostConstruct
    void open() {
        System.out.println("Connected as " + sender);
    }
    @PreDestroy
    void close() {
        System.out.println("Disconnected");
    }
}
```

### Les patterns de Jakarta CDI
![alt text](image-10.png)

**proxy**
![alt text](image-11.png)

**client proxy**
![alt text](image-12.png)

###### La dépendance ambiguë

- Chaque point d'injection doit avoir un fournisseur, et un seul.
- Deux stratégies pour un même contexte : le conteneur ne choisit pas, il refuse de démarrer.
- Aucun bean : il refuse aussi, avec Unsatisfied dependencies.

on utiliser donc `@Named` pour distinger les bean
```java
@Named("card")
@ApplicationScoped
public class CardGateway implements PaymentGateway { ... }

@Named("twint")
@ApplicationScoped
public class TwintGateway implements PaymentGateway { ... }

@ApplicationScoped
public class Checkout {
    @Inject @Named("card") PaymentGateway card;
    @Inject @Named("twint") PaymentGateway twint;
}
```
`@Qualifier` = fait d'une annotation un qualifier.
```java
@Qualifier
@Retention(RUNTIME)
@Target({TYPE, METHOD, FIELD, PARAMETER})
public @interface Card {}

@Card
@ApplicationScoped
public class CardGateway implements PaymentGateway { ... }
```
`@Alternative` = remplace un autre bean du même type, sans toucher aux points d'injection. On utiliser `@Priority(n)` pour donner la prio

`Instance<T>` = choisir la starts a l'execution
```java
@ApplicationScoped
public class Checkout {
    @Inject @Any
    Instance<PaymentGateway> gateways;

    public boolean pay(String method, String email, int amount) {
        for (PaymentGateway gateway : gateways) {
            if (gateway.supports(method)) {
                return gateway.charge(email, amount);
            }
        }
        throw new IllegalArgumentException("No gateway for " + method);
    }
}
```
*`@Any` demande tous les beans du type, quel que soit leur qualifier. Sans lui, `Instance<T>` ne voit que les beans sans qualifier.*

`@Produces` = pour les factory, contneur appel pour crée une objet
```java
@ApplicationScoped
public class Producers {
    @Produces // bim badam bing, factory is going
    Clock clock() {
        return Clock.systemUTC();
    }

    @Produces @Named("sender")
    String sender() {
        return "tickets@baindefoule.ch";
    }
}

@Inject Clock clock;
@Inject @Named("sender") String sender;
```

###### Interceptor
en gros, c'est un proxy mais il modifie le comportement en ajoutant de la logic puis transmet l'appel
![alt text](image-13.png)

binding :
```java
@InterceptorBinding     // crée le binding
@Retention(RUNTIME)
@Target({TYPE, METHOD})
public @interface Logged {}

@Logged
@Interceptor        // dit que c'est l'interceptor
@Priority(Interceptor.Priority.APPLICATION)
public class LoggedInterceptor {
    @AroundInvoke // methods call
    Object log(InvocationContext ctx) throws Exception {
        String name = ctx.getMethod().getName();
        System.out.println("Before " + name);
        try {
            return ctx.proceed();
        } finally {
            System.out.println("After " + name);
        }
    }
}

@Logged
@ApplicationScoped
public class ReservationService {
    public void reserve(String email, int quantity) {
        System.out.println(quantity + " tickets reserved");
    }
}
```

**décorator** = check la super presse de MCR mate
```java
@Decorator
@Priority(Interceptor.Priority.APPLICATION)
public class SignatureDecorator implements Mailer {
    @Inject @Delegate
    Mailer mailer;

    public void send(String to, String message) {
        mailer.send(to, message + " -- Bain de foule");
    }
}
```
**observer**
```java
@ApplicationScoped
public class ReservationService {
    @Inject Event<Reservation> reserved;

    public void reserve(String email, int quantity) {
        reserved.fire(new Reservation(email, quantity));
    }
}

@ApplicationScoped
public class Statistics {
    void onReserved(@Observes Reservation reservation) {
        tickets += reservation.quantity();
    }
}
```

#### Les doublures de test
l'injection rend une classe testable
l'idée c'est que tu passe des objets de test pour voir si tous marche bien
```java
public class ReservationService {
    private static final int PRICE = 90;
    private final PaymentGateway gateway;
    private final Mailer mailer;
    // le constructeur reçoit gateway et mailer a tester
    public boolean reserve(String email, int quantity) {
        if (!gateway.charge(email, quantity * PRICE)) {
            return false;
        }
        mailer.send(email, quantity + " tickets reserved");
        return true;
    }
}
```
###### Arrange, Act, Assert
Un test unitaire se lit en trois temps.
- **Arrange** : le test prépare la classe sous test et ses doublures.
- **Act** : il appelle la méthode à tester.
- **Assert** : il vérifie le résultat.

###### Mockito
Mockito fabrique une doublure à partir d'une interface ou d'une classe.
```java
PaymentGateway gateway = mock(PaymentGateway.class);
gateway.charge("ada@example.com", 180);   // false
```
###### pattern Stub
- Stub gère les dépendance qui fournice des données
- le Test prepare les reponses du stub et call la classes de sous test
- le test check les resultas

![alt text](image-14.png)
```java
@Test
void reservesWhenThePaymentIsAccepted() {
    // Arrange
    PaymentGateway gateway = mock(PaymentGateway.class);
    Mailer mailer = mock(Mailer.class);
    when(gateway.charge("ada@example.com", 180)).thenReturn(true);
    var service = new ReservationService(gateway, mailer);

    // Act
    boolean reserved = service.reserve("ada@example.com", 2);

    // Assert
    assertTrue(reserved);
}
```

###### pattern Mock
- Mock gère les dépendance call la class de sous-test
- Le test check les appels après coup

![alt text](image-15.png)
```java
@Test
void sendsTheConfirmation() {
    // Arrange
    PaymentGateway gateway = mock(PaymentGateway.class);
    Mailer mailer = mock(Mailer.class);
    when(gateway.charge("ada@example.com", 180)).thenReturn(true);
    var service = new ReservationService(gateway, mailer);

    // Act
    service.reserve("ada@example.com", 2);

    // Assert
    verify(mailer).send("ada@example.com", "2 tickets reserved");
}
```

![alt text](image-16.png)

###### Le fake (doublure) 💸💸💸💸 🥀🥀🥀🥀
- c'est une vrais implémentaion mais simplfier
- Le test l'interroge comme un objet classic

```java
class FakeMailer implements Mailer {
    private final List<String> sent = new ArrayList<>();

    public void send(String to, String message) {
        sent.add(to + ": " + message);
    }

    List<String> sent() {
        return sent;
    }
}
```

à utiliser :
- Remplacer ce qui sort du processus : une API externe, une base de données, des fichiers, l'horloge.
- Ne pas remplacer un objet valeur, ni la classe sous test.
- Vérifier seulement les appels qui comptent pour le métier.

### Tester une application CDI
- `@HelidonTest` démarre le conteneur pour la classe test
- conteneur inject les vais beans
- Test check l'assemblage

```java
@HelidonTest
class ReservationServiceTest {
    @Inject
    ReservationService service;

    @Test
    void reserves() {
        assertTrue(service.reserve("ada@example.com", 2));
    }
}
```
![alt text](image-17.png)

## Présentation, sérialisation et communication

#### Couche Présentation
c'est la couche qui permette d'interagir avec l'app
![alt text](image-18.png)
sont rôle est :
- **Décoder la requête** : l'URL, les en-têtes, le corps.
- **Valider sa forme** : un champ manquant, un format invalide.
- **Appeler la couche métier**, qui applique les règles.
- **Encoder la réponse** : un code de statut, un corps.

###### Data Transfer Object (DTO)
c'est une objet qui permtte de géré des donné a travert les tier
```java
public class Concert {
    private final Long id;
    private final String artist;
    ...
}

public record ConcertDto(Long id,String artist, ...) {}
```
ça publie que ce que l'on veux rendre publique

*🤓☝️ erm actually : Le terme vient de Martin Fowler, Patterns of Enterprise Application Architecture, 2002.*

###### Le mapper
ça traduit un objet métier en DTO ou inversément
ça isole le contact (genre si on change l'objet le DTO peut rester le meme)

Délégué à des outils (MapStruct, ModelMapper, etc.), il expose souvent trop d'information.

```java
public class ConcertMapper {
    public static ConcertDto toDto(Concert concert) {
        return new ConcertDto(
                concert.getId(),
                concert.getArtist(),
                ...
            );
    }
}
```

###### trajet d'une requête
![alt text](image-19.png)
- **ressource** chope la REQ HTTP et call un service
- **service** rend un objet metier
- **maper** en crée un DTO (que le framework écrit en JSON)


### Jakarta REST dans Helidon *(TechSkippable ⏭)*
![alt text](image-20.png)
###### Ressource
```java
@Path("/concerts")
@ApplicationScoped
@Produces(MediaType.APPLICATION_JSON)
public class ConcertResource {
    @Inject ConcertService concerts;

    @GET
    @Path("/{id}")
    public ConcertDto find(@PathParam("id") long id) {
        return concerts.find(id)
                .map(ConcertMapper::toDto)
                .orElseThrow(NotFoundException::new);
    }
}
```
- `@Path` et `@GET` relient une URL et un verbe HTTP à une méthode.
- `@PathParam` lit un morceau de l'URL et le convertit.
- `@Produces` annonce le format de la réponse. La méthode rend un objet : Jersey l'écrit.

###### Le code de statut
```java
@POST
@Consumes(MediaType.APPLICATION_JSON)
public Response schedule(@Valid ConcertRequest request) {
    var concert = concerts.schedule(
            request.artist(), request.stage(), request.startsAt());
    var location = URI.create("/concerts/" + concert.getId());
    return Response.created(location)
            .entity(ConcertMapper.toDto(concert))
            .build();
}
```
- Le code de statut dit au client ce qui s'est passé. Par défaut, une méthode qui rend un objet répond **200**.
- Une exception comme `NotFoundException`, dans `find`, répond **404**.
- Response.created choisit le code : **201** et retourne l'URL du concert créé.
- `@Valid` refuse une requête mal formée : **400**.

###### Les tests d'intégration de la couche présentation
```java
@HelidonTest
class ConcertResourceTest {
    @Inject WebTarget target;

    @Test
    void anUnknownConcertGets404() {
        try (Response response = target
                .path("/concerts/42").request().get()) {
            assertEquals(404, response.getStatus());
        }
    }
}
```

- `@HelidonTest` démarre le serveur sur un port libre.
- Le `WebTarget` injecté est un client HTTP qui pointe sur ce serveur.
- Le test passe par HTTP : il vérifie le routage, la sérialisation et les codes de statut.

### HTTP vu du serveur
#### Logic
##### Mapper les erreurs métier
La couche metier crée une exception (qui parle du metier) → `ExceptionMapper` traduit en réponse (code de statue ou corps)

*Mapper utiliser est le proche de l'execption*
##### La requête rejouée
Client qui a pas de réponce 🥀 → relancer une REQ et on utiliser une **clé d'idempotence**

Server ne crée qu'un seul clé, les essai suivant réutilise la meme clé

##### La modification concurrente
en gros, si y a 2 client qu'y veul modif la meme ressource. On utilise un **ETag** d'en l'en-tête qui permette de dire la version de la ressource qu'on veux changer et du coup s'il a déja été changer, on renvoie un **412** et on refuse (comme vue en DIA)
##### Une architecture sans état
HTTP permette de faire une architecture REST (chaque REQ contiant tous ce qu'il faut pour la traiter)

Par exemple, Helidon n'a pas de session HTTP : un bean `@SessionScoped` y échoue.

#### *(TechSkippable ⏭)*
###### Mapper les erreurs métier
```java
@Provider
public class StageBusyMapper
        implements ExceptionMapper<StageBusyException> {
    @Override
    public Response toResponse(StageBusyException e) {
        var problem = new Problem("Stage busy", 409, e.getMessage());
        return Response.status(409)
                .type("application/problem+json")
                .entity(problem)
                .build();
    }
}
```
```json
{
  "title": "Stage busy",
  "status": 409,
  "detail": "Grande scène is taken at 2027-07-09T21:00"
}
```

###### La requête rejouée
```java
@POST
@Consumes(MediaType.APPLICATION_JSON)
public Response reserve(@HeaderParam("Idempotency-Key") String key,
                        ReservationRequest request) {
    var reservation = reservations.reserve(
            key, request.email(), request.quantity());
    var location = URI.create("/reservations/" + reservation.id());
    return Response.created(location).build();
}

// ReservationService
public Reservation reserve(String key, String email, int quantity) {
    return byKey.computeIfAbsent(key, k ->
            new Reservation(ids.incrementAndGet(), email, quantity));
}
```

###### La modification concurrente
```java
@PUT
@Consumes(MediaType.APPLICATION_JSON)
public Response update(@PathParam("id") long id, StageDto dto,
                       @Context Request request) {
    var stale = request.evaluatePreconditions(tag(stages.find(id)));
    if (stale != null) {
        return stale.build(); // 412 Precondition Failed
    }
    return respond(stages.update(id, dto.name(), dto.capacity()));
}

private static EntityTag tag(Stage stage) {
    return new EntityTag(String.valueOf(stage.version()));
}
```

```
GET                → 200, ETag: "1"
PUT, If-Match: "1" → 200, ETag: "2"
PUT, If-Match: "1" → 412
```
### Résumé : Choix de format
![alt text](image-27.png)
### La sérialisation Java
**Sérialiser** = obj → [bytes] (comme pour le projet de DAI online)

```java
public class Ticket implements Serializable {
    private static final long serialVersionUID = 1L;
    private final String holder;
    private final int quantity;
    private final transient String accessCode;

    public Ticket(String holder, int quantity,
                  String accessCode) { ... }
}
```
- `Serializable` est une interface sans méthode : elle autorise Java à écrire tous les champs de l'objet.
- `serialVersionUID` numérote la version de la classe. À la lecture, un numéro différent est refusé.
- Un champ `transient` n'est pas écrit, un champ `static` non plus.

###### L'aller-retour
`ObjectOutputStream` écrit l'objet, `ObjectInputStream` le relit.
*le champ `transient` vaut null*
*y a la nom de classe d'en l'output*
```
106 bytes
Ticket{holder='Ada', quantity=2, accessCode=null}
```
```java
var ticket = new Ticket("Ada", 2, "X7K2");

var bytes = new ByteArrayOutputStream();
try (var out = new ObjectOutputStream(bytes)) {
    out.writeObject(ticket);
}
System.out.println(bytes.size() + " bytes");

try (var in = new ObjectInputStream(
        new ByteArrayInputStream(bytes.toByteArray()))) {
    var copy = (Ticket) in.readObject();
    System.out.println(copy);
}
```

###### Externalizable
c'est just une class qui gère son `ObjectOutputStream` ↔ `ObjectInputStream`
pour re-crée l'objet, java crée l'obj en passant par le constructeur pui appelle `readExternal`

```java
public class Ticket implements Externalizable {
    private String holder;
    private int quantity;
    public Ticket() {}

    public void writeExternal(ObjectOutput out) throws IOException {
        out.writeUTF(holder);
        out.writeInt(quantity);
    }

    public void readExternal(ObjectInput in) throws IOException {
        holder = in.readUTF();
        quantity = in.readInt();
    }
}
```

###### Sécurité
Désérialiser des bytes mal géré peu ammener a l'execution de code

on peut utiliser `ObjectInputFilter` pour limiter a une list de classes donné

À une frontière, préférer un format qui ne porte que des données.

*filter*
```java
var filter = ObjectInputFilter.Config
        .createFilter("ch.heigvd.amt.**;java.base/*;!*");

try (var in = new ObjectInputStream(
        new ByteArrayInputStream(bytes))) {
    in.setObjectInputFilter(filter);
    return in.readObject();
}
```

###### RMI
RMI (Remote Method Invocation)
call une méthode d'un objet sur une autre JVM comme si on était local

client call une **proxy** du target obj avec les arguments → choper le resulta via a la serialsation java 🤯

```java
public interface TicketOffice extends Remote {
    Ticket buy(String holder, int quantity)
            throws RemoteException;
}

// Le serveur exporte l'objet et publie son stub
var stub = UnicastRemoteObject.exportObject(OFFICE, 0);
var registry = LocateRegistry.createRegistry(1099);
registry.rebind("office", stub);

// Le client, dans une autre JVM
var registry = LocateRegistry.getRegistry("localhost", 1099);
var office = (TicketOffice) registry.lookup("office");
System.out.println(office.buy("Ada", 2));
```
- Chaque méthode déclare `RemoteException` : l'appel traverse le réseau et peut échouer seul.
- Le serveur publie un **stub** dans un registre. Le client l'y cherche par son nom.
- `office` est un proxy : `buy` s'exécute dans l'autre JVM.
- Le billet reçu est une copie : son champ `transient` vaut `null`.

### XML
XML (Extensible Markup Language)
Un schéma décrit la structure d'un document et permet de le valider : XSD (XML Schema), ou DTD, plus ancien.

XSLT taransfom une doc en autre (en HTML par exemple)


#### Les parseurs XML
![alt text](image-21.png)
##### Le parseur DOM
Lit tous le doc → rend une arbre en mémoire
(+)doc long = (+)memorie cost
```java
Document document = DocumentBuilderFactory.newInstance()
        .newDocumentBuilder()
        .parse(xml);

NodeList artists = document.getElementsByTagName("artist");
for (int i = 0; i < artists.getLength(); i++) {
    System.out.println(artists.item(i).getTextContent());
}
```
##### Le parseur SAX
Lit le doc en flux → call les methods a chaque événement (début d'un elem, debut d'un text, fin d'un elem)

Garde rien en mémoire a la fin
memorie cost constant
```java
var handler = new DefaultHandler() {
    final StringBuilder text = new StringBuilder();
    public void startElement(String uri, String localName,
                             String name, Attributes attributes) {
        text.setLength(0);
    }
    public void characters(char[] ch, int start, int length) {
        text.append(ch, start, length);
    }
    public void endElement(String uri, String localName, String name) {
        if (name.equals("artist")) {
            System.out.println(text);
        }
    }
};
SAXParserFactory.newInstance().newSAXParser().parse(xml, handler);
```

##### Le parseur StAX
En gros, notre code call `next` et on gère la boucle (c'est un stream 💀)
La mémoire reste constante, comme avec SAX, et le code se lit de haut en bas.

```java
XMLStreamReader reader = XMLInputFactory.newInstance()
        .createXMLStreamReader(xml);
while (reader.hasNext()) {
    if (reader.next() == XMLStreamConstants.START_ELEMENT
            && reader.getLocalName().equals("artist")) {
        System.out.println(reader.getElementText());
    }
}
```

##### JAXB
Jakarta XML Binding (JAXB)
ça link les class au doc XML
***marshal*** *write un obj, **unmarshal** le relit*
```java
@XmlRootElement(name = "programme")
public class Programme {
    @XmlAttribute
    public int year;

    @XmlElement(name = "concert")
    public List<Entry> concerts;

    public Programme() {}
    ...
}
```
```xml
<programme year="2027">
    <concert id="1">
        <artist>Zaho de Sagazan</artist>
        <stage>Grande scène</stage>
    </concert>
</programme>
```
##### Le schéma XSD
c'est du XML mais qui a pour bute de validé la structure d'autre doc XML
```XSD
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="programme">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="concert" maxOccurs="unbounded">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="artist" type="xs:string"/>
              <xs:element name="stage" type="xs:string"/>
            </xs:sequence>
            <xs:attribute name="id" type="xs:long" use="required"/>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
      <xs:attribute name="year" type="xs:int" use="required"/>
    </xs:complexType>
  </xs:element>
</xs:schema>
```
###### La validation par le schéma
```java
var factory = SchemaFactory.newInstance(
        XMLConstants.W3C_XML_SCHEMA_NS_URI);
Schema schema = factory.newSchema(
        Validation.class.getResource("/schema/programme.xsd"));
try {
    var document = new StreamSource(new StringReader(xml));
    schema.newValidator().validate(document);
    System.out.println("Valid");
} catch (SAXException e) {
    System.out.println("Invalid: " + e.getMessage());
}
```
- Un document se valide contre le schéma avant d'être lu : l'erreur est trouvée à la frontière.
- Le validateur dit où le document s'écarte du schéma.
- Celui qui écrit le document peut faire la même vérification avant de l'envoyer.

##### Limit du XML
- **Verbeux** : chaque valeur est entourée de deux balises.
- **Coûteux à lire** : c'est du texte, à analyser caractère par caractère.
- **Sans données binaires** : une image doit être encodée en Base64, un tiers plus lourde.
- **Complexe** : espaces de noms, attribut ou élément, plusieurs langages de schéma.
- **Dangereux par défaut** : un parseur du JDK lit le fichier qu'un document reçu lui désigne.

![alt text](image-23.png)

##### *(TechSkippable ⏭)*
###### JAXB et Jakarta REST
```java
@Path("/programme")
@ApplicationScoped
public class ProgrammeResource {
    @Inject ConcertService concerts;

    @GET
    @Produces(MediaType.APPLICATION_XML)
    public Programme programme() {
        var entries = concerts.list().stream()
                .map(c -> new Programme.Entry(
                        c.getId(), c.getArtist(), c.getStage()))
                .toList();
        return new Programme(2027, entries);
    }
}
```
- Avec `@Produces(APPLICATION_XML)`, Jersey confie l'objet rendu à JAXB.
- La couche métier ne change pas : le format est l'affaire de la ressource.
- Un client qui n'accepte que JSON reçoit **406** : c'est la négociation de contenu.

###### Du schéma aux classes
```java
var concert = new Programme.Concert();
concert.setId(1);
concert.setArtist("Zaho de Sagazan");
concert.setStage("Grande scène");

var programme = new Programme();
programme.setYear(2027);
programme.getConcert().add(concert);

var marshaller = JAXBContext.newInstance(Programme.class)
        .createMarshaller();
marshaller.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, true);
marshaller.marshal(programme, System.out);
```
- **XJC**, le compilateur de JAXB, lit le XSD et génère `Programme` : ses champs, ses accesseurs et ses annotations.
- Un plugin Maven le lance à chaque build. Les classes générées restent dans `target` : on ne les modifie pas.
- Quand le schéma change, le code qui s'en écarte ne compile plus.

### JSON
JSON (JavaScript Object Notation)
6 types : objet, tableau, chaîne, nombre, booléen et null
#### Date en JSON
y a pas de standard (no shit)
des gens écrive : `[2027, 7, 9, 21, 0]` ou `"2027-07-09T21:00:00"`
*(tbh je sais pas pk y a ça)*

#### Limite
- **Peu de types** : ni date, ni décimal exact, ni distinction entre entier et flottant.
- **Sans données binaires** : Base64, comme en XML.
- **Sans schéma obligatoire** : le contrat est dans la documentation, et l'erreur se voit à l'exécution.
- **Du texte** : les noms des champs sont répétés dans chaque objet.

##### *(TechSkippable ⏭)*
###### JSON et Jakarta REST
```java
public record ConcertDto(
        Long id,
        String artist,
        String stage,
        LocalDateTime startsAt) {}

@GET
@Path("/{id}")
@Produces(MediaType.APPLICATION_JSON)
public ConcertDto find(@PathParam("id") long id) { ... }
```
- Avec `@Produces(APPLICATION_JSON)`, Jersey confie l'objet rendu à une bibliothèque JSON : ici Jackson.
- Un record se lit et s'écrit sans annotation : un champ par composant, à son nom.
- La même bibliothèque relit le corps d'un `POST`.

#### Le contrat
```
paths:
  /concerts/{id}:
    get:
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ConcertDto'
components:
  schemas:
    ConcertDto:
      properties:
        startsAt:
          format: date-time
```
- OpenAPI décrit l'API dans un fichier : les routes, les paramètres, la forme des corps.
- Helidon le génère depuis les ressources et les DTO, et le sert sur `/openapi`.
- Renommer ou retirer un champ casse les clients. En ajouter un ne casse que ceux qui refusent un champ inconnu.

Note du prof  : c'est de la merde, a eviter, pas interoperable

### Protobuf et gRPC

#### Protobuf
c'est un format binaire, indépendant du langage, conçu par Google.
ça permette de serialzer des données

ça resemble a ça
```Protobuf
syntax = "proto3";

message Concert {
  int64 id = 1;
  string artist = 2;
  string stage = 3;
  string starts_at = 4;
}

message ConcertId { int64 id = 1; }

service ConcertCatalog {
  rpc Find (ConcertId) returns (Concert);
}
```
- Un fichier `.proto` décrit les messages : c'est le schéma, et il est obligatoire.
- Le compilateur `protoc` en génère les classes, dans chaque langage.
- Les bytes portent le numéro d'un champ, jamais son nom.

![alt text](image-24.png)

#### gRPC
*is a cross-platform high-performance remote procedure call (RPC) framework.*
crée par Google 💀

![alt text](image-25.png)
- gRPC appelle une méthode distante : la requête et la réponse sont des messages Protobuf, portés par HTTP/2.
- Le fichier `.proto` décrit aussi le service : client et serveur en sont générés, dans des langages différents.
- C'est une autre présentation de la même couche métier, à côté de l'API REST.

###### avec Helidon *(TechSkippable ⏭)*
```java
@Grpc.GrpcService("ConcertCatalog")
@ApplicationScoped
public class ConcertCatalog {
    @Inject ConcertService concerts;
    @Grpc.Unary("Find")
    public Concert find(ConcertId id) {
        var concert = concerts.find(id.getId()).orElseThrow();
        return Concert.newBuilder()
                .setId(concert.getId())
                .setArtist(concert.getArtist())
                .setStage(concert.getStage())
                .setStartsAt(concert.getStartsAt().toString())
                .build();
    }
}
```
- `@Grpc.GrpcService` fait d'un bean un service gRPC, @Grpc.Unary d'une méthode un appel simple.
- `ConcertId` et `Concert` sont les classes que `protoc` a générées. Un message se construit par son builder.
- L'appel distant s'écrit comme une méthode : un message reçu, un message rendu

#### Limite
- **Illisible sans outil** : ni curl ni l'onglet réseau du navigateur ne montrent le contenu d'un message.
- **Une étape de build** : il faut générer du code, dans chaque langage, à chaque changement du schéma.
- **Peu adapté au navigateur** : gRPC demande un proxy.
- **Une discipline** : les numéros des champs ne se réutilisent jamais.