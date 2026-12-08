<div align="center">

# Axepta BNP Paribas KVP 1.0 – Module de paiement Magento 2

![PHP](https://img.shields.io/badge/PHP-7.1%20%E2%86%92%208.4-blue)
![Magento](https://img.shields.io/badge/Magento-2.3.5%20%E2%86%92%202.4.9-orange)
![API](https://img.shields.io/badge/API%20Axepta-KVP%201.0-lightgrey)
[![Release](https://img.shields.io/github/v/release/AxeptaBNPParibas/AxeptaKVP-Magento2-plugin)](https://github.com/AxeptaBNPParibas/AxeptaKVP-Magento2-plugin/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/AxeptaBNPParibas/AxeptaKVP-Magento2-plugin/total)](https://github.com/AxeptaBNPParibas/AxeptaKVP-Magento2-plugin/releases)

</div>

> [!NOTE]
> Ce module utilise l'**API Axepta KVP 1.0** (page de paiement `paymentpage.axepta.bnpparibas`). Pour l'API **REST 2.0**, voir les modules [AxeptaOnline](https://github.com/AxeptaBNPParibas).

## Présentation

Le module Axepta BNP Paribas pour Magento 2 / Adobe Commerce permet d'accepter des paiements sécurisés via Axepta BNP Paribas, avec l'API KVP 1.0.

**Version actuelle : 1.6.0**

## Compatibilité

| | Minimum | Maximum |
|---|---|---|
| Magento 2 / Adobe Commerce | 2.3.5 | 2.4.9 |
| PHP | 7.1 | 8.4 |

Magento 2 / Adobe Commerce **2.3.5** à **2.4.9**. La version de PHP utilisable dépend aussi de celle que supporte votre version de Magento 2.

## 💳 Moyens de paiement

À activer par compte, selon le contrat souscrit :

- **Cartes** : CB, Visa, Mastercard, American Express
- **Portefeuilles et paiements alternatifs** : PayPal, Alipay, WeChat Pay, UnionPay, Paysafecard
- **Virements et banques en ligne** : Sofort, iDEAL, Bancontact, EPS, Przelewy24, MyBank, TrustPay, Multibanco, Zimpler, MyClear FPX, RHB Bank, eNets, POLi, Boleto Bancário, Finnish eBanking
- **Prélèvement** SEPA
- **Paiement en plusieurs fois** : Cetelem 3X, 4X et Presto
- Klarna

## ✨ Fonctionnalités

- **Comptes marchands par pays et par devise** : la boutique propose le compte qui correspond au pays et à la devise du client. Chaque compte a ses propres moyens de paiement et son mode test.
- **Affichage** : redirection vers la page de paiement Axepta, ou page intégrée à la boutique (iFrame).
- **Capture** : automatique, différée d'un délai défini, ou manuelle depuis l'administration.
- **Paiement en un clic** : enregistrement de la carte (CB, Visa, Mastercard, Amex) pour les paiements suivants, à la demande du client.
- **Abonnements** : paiements récurrents par carte ou PayPal, déclenchés par tâche planifiée ; le client gère ses abonnements depuis son compte.
- **Remboursements** totaux ou partiels, et annulation d'une autorisation non capturée, depuis l'administration.
- **3-D Secure 2**, avec exemption possible sous un montant défini.
- **Notifications serveur** : signature HMAC vérifiée ; la commande est mise à jour même si le client ne revient pas sur la boutique.
- **Historique des transactions Axepta** sur chaque commande.
- **Journaux de debug** activables et téléchargeables depuis l'administration.

## 🆕 Nouveautés de la version 1.6.0

- Plus de clé d'activation : vous activez vous-même les moyens de paiement souscrits auprès de votre conseiller. Une fenêtre vous le rappelle à chaque activation.
- Devise du compte choisie dans une liste.
- Corrections de sécurité, de compatibilité PHP et d'affichage : voir le `CHANGELOG.md` du module.

## 📦 Installation

1. Téléchargez le zip de la [dernière version](https://github.com/AxeptaBNPParibas/AxeptaKVP-Magento2-plugin/releases/latest).
2. Installez le module selon la procédure Magento standard décrite dans le package, puis lancez :
   ```bash
   bin/magento setup:upgrade
   bin/magento setup:di:compile
   bin/magento cache:flush
   ```
3. Ouvrez **Stores → Configuration → Ventes → Moyens de paiement → Axepta** et renseignez vos comptes marchands.

## 🛟 Support

📧 France : [assistance.ecommerce@bnpparibas.com](mailto:assistance.ecommerce@bnpparibas.com)

📧 Benelux : [support@axepta.be](mailto:support@axepta.be)
