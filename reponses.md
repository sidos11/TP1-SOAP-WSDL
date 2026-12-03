# TP1 - SOAP et WSDL
Binôme : Sidahmed Emed (matricule 24148)

## Étape 1
1. @WebService fait de EmpruntService un service web.
   @WebFault fait de LivreIndisponibleException une erreur déclarée dans le contrat.
2. JAXB doit d'abord créer l'objet (new Emprunt()) à partir du XML reçu, puis remplir ses champs.
   Il ne sait pas quels arguments passer à un constructeur avec paramètres, donc il lui faut un
   constructeur sans argument.

## Étape 2
1. URL : http://localhost:8080/bib/EmpruntService
   Opérations : emprunterLivre (in: emprunterLivre, out: emprunterLivreResponse, fault: LivreIndisponibleException)
   et rendreLivre (in: rendreLivre, out: rendreLivreResponse).
2. style=document, use=literal, SOAP 1.1 (namespace wsdl/soap/).
3. isbn et dateRetour sont de type xs:string. La règle de format de l'ISBN n'apparaît pas
   (pas de pattern) : elle n'existe que dans le code Java. Tous les éléments sont minOccurs="0".
4. idAdherent et isbn n'ont pas de préfixe (schéma sans elementFormDefault="qualified").
   Seul l'élément racine emprunterLivre a le préfixe bib:.
5. HTTP = transport, XML = format des données, SOAP = enveloppe (Envelope/Header/Body),
   WSDL = contrat décrivant le service (pas dans le message).
   (Observé avec curl -i : ligne POST et en-têtes = HTTP ; <?xml ...?> = XML ; Envelope/Body = SOAP.)

## Étape 3
1. SOAP envoie une enveloppe XML dans le corps de la requête ; un GET n'a pas de corps.
   L'opération est décrite dans le message, pas dans l'URL, donc POST même pour lire.
2. Non : le serveur ne traite pas ce bloc et il n'est pas mustUnderstand, donc il est ignoré.
3. Le service ne répond rien au message SOAP 1.2 (curl : Empty reply from server).
   Le binding lu à l'étape 2 est SOAP 1.1 : l'enveloppe 1.2 n'est pas acceptée.
4. Les 5 erreurs :
   1. <soap:envelope> -> <soap:Envelope> (casse) : XML mal formé, pas de réponse
   2. </rendreLivre> -> </bib:rendreLivre> : XML mal formé, pas de réponse
   3. Header après Body -> avant Body : aucune erreur côté serveur
   4. namespace bibliotheque -> bib : sans correction, 500 vide ; corrigé, 200
   5. <bib:numero> -> <numeroEmprunt> : aucune erreur tant que rendreLivre ignorait son paramètre ;
      après l'étape 4, Fault Client "Numéro d'emprunt inconnu : null".
   Sans erreur côté serveur : 3 et 5 (au moment du test).

## Étape 4
1. Cas 1 (ISBN 978-2-10) : faultcode S:Client, faultstring "ISBN mal formé : 978-2-10", HTTP 500.
   Cas 2 (livre déjà emprunté) : faultcode S:Server, faultstring "Livre indisponible", HTTP 500.
2. <detail> contient l'élément LivreIndisponible avec isbn et retourPrevu.
   Sa structure est décrite dans le WSDL par la fault LivreIndisponibleException (portType et binding),
   qui référence l'élément tns:LivreIndisponible défini dans le XSD.
3. JAX-WS a choisi Server. À mon avis Client serait plus juste (demande valide mais situation métier).
4. mustUnderstand="1" : Fault S:MustUnderstand car le serveur ne comprend pas le bloc jeton.
   Avec "0" : le bloc est ignoré et la requête est traitée.
5. Fault 1.2 vs 1.1 : faultcode/faultstring deviennent Code/Value et Reason/Text (avec xml:lang),
   Client/Server deviennent Sender/Receiver, detail devient Detail,
   et le namespace de l'enveloppe change (2003/05/soap-envelope).

Remarque : le pom.xml du TP ne déclare que jaxws-rt. Il a fallu ajouter saaj-impl et jaxb-runtime
pour que les Faults fonctionnent, et lancer le serveur avec java -cp.

## Étape 5
1. Opération emprunterLivre ; message de fault LivreIndisponibleFault (fault LivreIndisponible) ;
   action SOAP : http://supnum.mr/bib/emprunterLivre.
2. public EmpruntType emprunterLivre(String idAdherent, String isbn) throws LivreIndisponibleFault
3. dateRetour est un XMLGregorianCalendar (xs:date dans le contrat). En partie A c'était un String (xs:string).
4. LivreIndisponibleFault : le nom vient du wsdl:message LivreIndisponibleFault.

## Étape 6
1. Oui, le WSDL publié est celui fourni : il contient le pattern de l'ISBN (xs:pattern) et le type xs:date.
2. Oui, il a fallu modifier 01-emprunter.xml : le schéma est en elementFormDefault="qualified",
   donc idAdherent et isbn doivent porter le préfixe bib: (sinon isbn vaut null, Fault Server).
   Le SOAPAction doit aussi être celui du WSDL (http://supnum.mr/bib/emprunterLivre).
3. Sans @SchemaValidation, l'ISBN 978-2-10 n'est pas refusé (200, un emprunt est créé) : le pattern est dans
   le WSDL mais n'est pas vérifié. Avec @SchemaValidation, il est refusé par une Fault S:Client :
   "cvc-pattern-valid: Value '978-2-10' is not facet-valid with respect to pattern ... for type 'IsbnType'".
4. Sans wsdlLocation, le WSDL publié n'est plus le fichier fourni mais un WSDL régénéré depuis les annotations
   et les classes Java. Le type IsbnType et son xs:pattern disparaissent (isbn devient xs:string) :
   la règle de format n'est plus dans le contrat. Les dates restent xs:date (annotations @XmlSchemaType
   des classes générées).

## Conclusion
1. Différences entre les WSDL : en B, isbn a un pattern et dateRetour est xs:date, alors qu'en A tout est
   xs:string ; en B les éléments sont obligatoires et le schéma est qualified, en A tout est minOccurs="0"
   et unqualified.
2. Si on renomme dateRetour dans le code, seul le projet A voit son contrat changer, car le WSDL est généré
   depuis le code. Risque : les clients existants cassent sans prévenir.
3. Service Paiement (.NET, PHP, Node.js) : contract-first, car plusieurs équipes et langages partagent le
   contrat. Prototype interne de deux jours : code-first, plus rapide, un seul consommateur.
