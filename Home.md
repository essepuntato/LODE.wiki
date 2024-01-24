@prefix : <http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xml: <http://www.w3.org/XML/1998/namespace> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@base <http://www.semanticweb.org/nicole/ontologies/2024/0/Prova> .

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova> rdf:type owl:Ontology .


#################################################################
#
#    Object Properties
#
#################################################################


###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#applicaPromozione

:applicaPromozione rdf:type owl:ObjectProperty ;
                   
                   rdfs:range :Promozione ;
                   
                   rdfs:domain :Utente .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#disponibileInStazione

:disponibileInStazione rdf:type owl:ObjectProperty ;
                       
                       rdfs:range :Stazione ;
                       
                       rdfs:domain :Veicolo .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#effettuaPercorso

:effettuaPercorso rdf:type owl:ObjectProperty ;
                  
                  rdfs:domain :Utente ;
                  
                  rdfs:range :Veicolo .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#effettuaPrenotazione

:effettuaPrenotazione rdf:type owl:ObjectProperty ;
                      
                      rdfs:range :Prenotazione ;
                      
                      rdfs:domain :Utente .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#lasciaRecensione

:lasciaRecensione rdf:type owl:ObjectProperty ;
                  
                  rdfs:range :Recensione ;
                  
                  rdfs:domain :Utente .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#posizioneVeicolo

:posizioneVeicolo rdf:type owl:ObjectProperty ;
                  
                  rdfs:range :Posizione ;
                  
                  rdfs:domain :Veicolo .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#possiedeVeicolo

:possiedeVeicolo rdf:type owl:ObjectProperty ;
                 
                 rdfs:domain :Utente ;
                 
                 rdfs:range :Veicolo .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#richiedeManutenzione

:richiedeManutenzione rdf:type owl:ObjectProperty ;
                      
                      rdfs:range :Manutenzione ;
                      
                      rdfs:domain :Veicolo .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#utilizzaTariffa

:utilizzaTariffa rdf:type owl:ObjectProperty ;
                 
                 rdfs:range :Tariffa ;
                 
                 rdfs:domain :Utente .





#################################################################
#
#    Data properties
#
#################################################################


###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#dataInizioPromozione

:dataInizioPromozione rdf:type owl:DatatypeProperty ;
                      
                      rdfs:domain :Promozione ;
                      
                      rdfs:range xsd:dateTime .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#dataManutenzioneProgrammata

:dataManutenzioneProgrammata rdf:type owl:DatatypeProperty ;
                             
                             rdfs:domain :Manutenzione ;
                             
                             rdfs:range xsd:dateTime .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#dataNascita

:dataNascita rdf:type owl:DatatypeProperty ;
             
             rdfs:domain :Utente ;
             
             rdfs:range xsd:dateTime .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#dataPrenotazione

:dataPrenotazione rdf:type owl:DatatypeProperty ;
                  
                  rdfs:domain :Prenotazione ;
                  
                  rdfs:range xsd:dateTime .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#dataRecensione

:dataRecensione rdf:type owl:DatatypeProperty ;
                
                rdfs:domain :Recensione ;
                
                rdfs:range xsd:dateTime .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#dataRegistrazione

:dataRegistrazione rdf:type owl:DatatypeProperty ;
                   
                   rdfs:domain :Utente ;
                   
                   rdfs:range xsd:dateTime .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#dataScadenzaPromozione

:dataScadenzaPromozione rdf:type owl:DatatypeProperty ;
                        
                        rdfs:domain :Promozione ;
                        
                        rdfs:range xsd:dateTime .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#dataUltimaManutenzione

:dataUltimaManutenzione rdf:type owl:DatatypeProperty ;
                        
                        rdfs:domain :Veicolo ;
                        
                        rdfs:range xsd:dateTime .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#oraFinePercorso

:oraFinePercorso rdf:type owl:DatatypeProperty ;
                 
                 rdfs:domain :Percorso ;
                 
                 rdfs:range xsd:dateTime .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#oraInizioPercorso

:oraInizioPercorso rdf:type owl:DatatypeProperty ;
                   
                   rdfs:domain :Percorso ;
                   
                   rdfs:range xsd:dateTime .





#################################################################
#
#    Classes
#
#################################################################


###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#30GiorniProvaGratuita

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#30GiorniProvaGratuita> rdf:type owl:Class ;
                                                                                  
                                                                                  rdfs:subClassOf :Promozione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Auto

:Auto rdf:type owl:Class ;
      
      rdfs:subClassOf :Veicolo .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Bicicletta

:Bicicletta rdf:type owl:Class ;
            
            rdfs:subClassOf :Veicolo .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#GPSSatellitare

:GPSSatellitare rdf:type owl:Class ;
                
                rdfs:subClassOf :Posizione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Intermedia

:Intermedia rdf:type owl:Class ;
            
            rdfs:subClassOf :Recensione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Istantanea

:Istantanea rdf:type owl:Class ;
            
            rdfs:subClassOf :Prenotazione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Manutenzione

:Manutenzione rdf:type owl:Class .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Monopattino

:Monopattino rdf:type owl:Class ;
             
             rdfs:subClassOf :Veicolo .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Negativa

:Negativa rdf:type owl:Class ;
          
          rdfs:subClassOf :Recensione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Occasionale

:Occasionale rdf:type owl:Class ;
             
             rdfs:subClassOf :Manutenzione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Oraria

:Oraria rdf:type owl:Class ;
        
        rdfs:subClassOf :Tariffa .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Percorso

:Percorso rdf:type owl:Class .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Positiva

:Positiva rdf:type owl:Class ;
          
          rdfs:subClassOf :Recensione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Posizione

:Posizione rdf:type owl:Class .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Prenotazione

:Prenotazione rdf:type owl:Class .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Programmata

:Programmata rdf:type owl:Class ;
             
             rdfs:subClassOf :Prenotazione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Promozione

:Promozione rdf:type owl:Class .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#PromozioniStagionali

:PromozioniStagionali rdf:type owl:Class ;
                      
                      rdfs:subClassOf :Promozione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#PuntoDiArrivo

:PuntoDiArrivo rdf:type owl:Class ;
               
               rdfs:subClassOf :Percorso .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#PuntoDiPartenza

:PuntoDiPartenza rdf:type owl:Class ;
                 
                 rdfs:subClassOf :Percorso .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Recensione

:Recensione rdf:type owl:Class .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Scooter

:Scooter rdf:type owl:Class ;
         
         rdfs:subClassOf :Veicolo .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Standard

:Standard rdf:type owl:Class ;
          
          rdfs:subClassOf :Tariffa .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Stazione

:Stazione rdf:type owl:Class .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#StazioneDiDeposito

:StazioneDiDeposito rdf:type owl:Class ;
                    
                    rdfs:subClassOf :Stazione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#StazioneDiRitiro

:StazioneDiRitiro rdf:type owl:Class ;
                  
                  rdfs:subClassOf :Stazione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Tariffa

:Tariffa rdf:type owl:Class .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#TariffaStandard

:TariffaStandard rdf:type owl:Class ;
                 
                 rdfs:subClassOf :Promozione .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Utente

:Utente rdf:type owl:Class .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#UtenteAnonimo

:UtenteAnonimo rdf:type owl:Class ;
               
               rdfs:subClassOf :Utente .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#UtenteBusiness

:UtenteBusiness rdf:type owl:Class ;
                
                rdfs:subClassOf :Utente .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#UtentePremium

:UtentePremium rdf:type owl:Class ;
               
               rdfs:subClassOf :Utente .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#UtenteRegistrato

:UtenteRegistrato rdf:type owl:Class ;
                  
                  rdfs:subClassOf :Utente .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Veicolo

:Veicolo rdf:type owl:Class .





#################################################################
#
#    Individuals
#
#################################################################


###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#05/07/2009

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#05/07/2009> rdf:type :UtenteRegistrato ,
                                                                                owl:NamedIndividual ,
                                                                                [ rdf:type owl:Restriction ;
                                                                                  owl:onProperty :dataNascita ;
                                                                                  owl:someValuesFrom xsd:dateTime
                                                                                ] ;
                                                                       
                                                                       owl:sameAs :Utente123 .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#10/01/2024

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#10/01/2024> rdf:type :UtenteRegistrato ,
                                                                                owl:NamedIndividual ,
                                                                                [ rdf:type owl:Restriction ;
                                                                                  owl:onProperty :dataRegistrazione ;
                                                                                  owl:someValuesFrom xsd:dateTime
                                                                                ] ;
                                                                       
                                                                       owl:sameAs :Utente123 .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#12/01/2024

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#12/01/2024> rdf:type owl:NamedIndividual ,
                                                                                [ rdf:type owl:Restriction ;
                                                                                  owl:onProperty :dataPrenotazione ;
                                                                                  owl:someValuesFrom xsd:dateTime
                                                                                ] ,
                                                                                [ rdf:type owl:Restriction ;
                                                                                  owl:onProperty :dataInizioPromozione ;
                                                                                  owl:someValuesFrom xsd:dateTime
                                                                                ] ,
                                                                                [ rdf:type owl:Restriction ;
                                                                                  owl:onProperty :dataRecensione ;
                                                                                  owl:someValuesFrom xsd:dateTime
                                                                                ] ;
                                                                       
                                                                       owl:sameAs :MonopattinoHW .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#15/01/2024

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#15/01/2024> rdf:type owl:NamedIndividual ,
                                                                                [ rdf:type owl:Restriction ;
                                                                                  owl:onProperty :dataScadenzaPromozione ;
                                                                                  owl:someValuesFrom xsd:dateTime
                                                                                ] ;
                                                                       
                                                                       owl:sameAs :MonopattinoHW .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#20/02/2024

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#20/02/2024> rdf:type owl:NamedIndividual ,
                                                                                [ rdf:type owl:Restriction ;
                                                                                  owl:onProperty :dataManutenzioneProgrammata ;
                                                                                  owl:someValuesFrom xsd:dateTime
                                                                                ] ;
                                                                       
                                                                       owl:sameAs :MonopattinoHW .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#20/10/2023

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#20/10/2023> rdf:type owl:NamedIndividual ,
                                                                                [ rdf:type owl:Restriction ;
                                                                                  owl:onProperty :dataUltimaManutenzione ;
                                                                                  owl:someValuesFrom xsd:dateTime
                                                                                ] ;
                                                                       
                                                                       owl:sameAs :MonopattinoHW .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#20CentesimiAlMinuto

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#20CentesimiAlMinuto> rdf:type :Tariffa ,
                                                                                         owl:NamedIndividual .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#22:50

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#22:50> rdf:type owl:NamedIndividual ,
                                                                           [ rdf:type owl:Restriction ;
                                                                             owl:onProperty :oraInizioPercorso ;
                                                                             owl:someValuesFrom xsd:dateTime
                                                                           ] ;
                                                                  
                                                                  owl:sameAs :MonopattinoHW .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#22:58

<http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#22:58> rdf:type owl:NamedIndividual ,
                                                                           [ rdf:type owl:Restriction ;
                                                                             owl:onProperty :oraFinePercorso ;
                                                                             owl:someValuesFrom xsd:dateTime
                                                                           ] ;
                                                                  
                                                                  owl:sameAs :MonopattinoHW .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Istantanea

:Istantanea rdf:type :Prenotazione ,
                     owl:NamedIndividual .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#MonopattinoHW

:MonopattinoHW rdf:type :Veicolo ,
                        owl:NamedIndividual ;
               
               :richiedeManutenzione :Occasionale ;
               
               :disponibileInStazione :PiazzaDellaRepubblica ;
               
               :posizioneVeicolo :PiazzaSanCarlo .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Occasionale

:Occasionale rdf:type :Manutenzione ,
                      owl:NamedIndividual .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#PiazzaDellaRepubblica

:PiazzaDellaRepubblica rdf:type :Posizione ,
                                owl:NamedIndividual .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#PiazzaSanCarlo

:PiazzaSanCarlo rdf:type :Posizione ,
                         owl:NamedIndividual .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Positiva

:Positiva rdf:type :Recensione ,
                   owl:NamedIndividual .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Sconto

:Sconto rdf:type :Promozione ,
                 owl:NamedIndividual .



###  http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#Utente123

:Utente123 rdf:type :Utente ,
                    owl:NamedIndividual ;
           
           :utilizzaTariffa <http://www.semanticweb.org/nicole/ontologies/2024/0/Prova#20CentesimiAlMinuto> ;
           
           :effettuaPrenotazione :MonopattinoHW ;
           
           :possiedeVeicolo :MonopattinoHW ;
           
           :effettuaPercorso :MonopattinoHW ;
           
           :lasciaRecensione :Positiva ;
           
           :applicaPromozione :Sconto .




###  Generated by the OWL API (version 3.4.2) http://owlapi.sourceforge.net