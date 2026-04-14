Il existe 2 fenêtres liées aux virements SEPA

# LFR_BP_BankAccount_DirectDeposit / Informations bancaires pour virements
Il s'agit simplement de la table C_BP_BankAccount mais qui limite aux enregistrements de type _C_BP_BankAccount.BPBankAcctUse = 'T'_.

# LFR_Payment_Selection_DirectDeposit / Préparation virements fournisseurs
Il s'agit d'une duplication de la fenêtre PaySelection avec l'ajout de plusieurs champs pour faciliter l'utilisation (et ne plus avoir à naviguer entre la fenêtre et le formulaire WPayPrint)
* LFR_PaySelectionScope : permet de choisir factures et/ou acomptes (et dans ce cas, un sous-onglet dédié apparait)
* LFR_C_PaySelection_CreateFrom : process qui appelle la classe Java standard, mais permet de plus facilement adapter les paramètres de lancement
* LFR_PaySelectionPrepaymentAdd : process qui va aller chercher les règlements de type acompte (sans facture) pour les insérer dans la table dédiée (LFR_PaySelectionPrepayment)
* LFR_PaySelectionCreateCheck : process qui appelle la classe Java standard, mais permet de plus facilement adapter les paramètres de lancement
* LFR_PaySelectionExport : process qui va générer le fichier SEPA (ou tout autre type d'export)
* LFR_PaySelectionCreatePayment : Création des règlements (hors acomptes) ; équivalent du WPayPrint.cmd_export()

# System Configurator

* LFR_PAYSELECTION_SEPA_DEBTOR_NAME : Nom du débiteur (Dbtr > Nm) utilisé dans le fichier SEPA, correspondant au titulaire du compte débité, par défaut issu de l’organisation.
* LFR_PAYSELECTION_SEPA_INITIATOR_NAME : Nom de l’émetteur utilisé dans le fichier de virement SEPA (Initiator), sinon utilisation du nom de l'organisation ou de la société.
* LFR_PAYSELECTION_SEPA_REMITTANCE_PREFIX : Préfixe ajouté au libellé des virements SEPA (Remittance Information), placé avant le contenu généré dynamiquement.
* LFR_PAYSELECTION_SEPA_REMITTANCE_TEMPLATE : Template du libellé SEPA avec variables (@...@) remplacées à partir des données facture (ex : @DocumentNo@, @DateInvoiced@).
* LFR_PAYSELECTION_SEPA_ENDTOENDID_TEMPLATE : Template pour générer l’identifiant EndToEnd du virement SEPA, généralement basé sur le ou les numéros de facture internes (DocumentNo), unique par transaction.
