---
title: Verifica preliminare in AEM Sites Optimizer
description: Scopri la verifica preliminare e i controlli di audit eseguiti per valutare la pagina prima della pubblicazione.
TQID: https://experienceleague.adobe.com/pZrPXBAaroTlpEsfSluFiLW2Noy4y5sD4dZHTsXgSfA
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '391'
ht-degree: 48%
---
# Verifica preliminare in AEM Sites Optimizer

![Dashboard risultati verifica preliminare](./assets/overview/hero.png){align="center"}

>[!NOTE]
>
>A partire da [AEM 2026.7.0 (versione 27083)](https://experienceleague.adobe.com/it/docs/experience-manager-cloud-service/content/release-notes/maintenance/2026/2026-7-0#release-27083), la verifica preliminare è incorporata nella barra degli strumenti dell&#39;Editor pagina di AEM Sites. Per ulteriori informazioni, vedere [Configurazione verifica preliminare](./setup.md).

La verifica preliminare in AEM Sites Optimizer consente di convalidare e ottimizzare le pagine prima che vengano pubblicate analizzando il contenuto, la struttura e le opportunità emerse con consigli fruibili. È progettata per autori, marketer e sviluppatori che desiderano garantire pagine di alta qualità, performanti e pronte per la pubblicazione riducendo al contempo la rielaborazione.

Avvia Verifica preliminare dall&#39;ambiente di authoring e seleziona **Analizza pagina** per eseguire i controlli di audit. Un controllo di audit valuta un aspetto della pagina, ad esempio i metadati, la struttura dell&#39;intestazione o il contrasto dei colori, e raggruppa i controlli di audit correlati in categorie, ad esempio **SEO** e **Accessibilità**. Verifica preliminare segnala quindi la percentuale di controlli di audit passati per la pagina, insieme alle opportunità trovate, ovvero gli aspetti specifici che è possibile migliorare, ciascuno con un consiglio actionable.

## Introduzione alla verifica preliminare

Iniziare a utilizzare la verifica preliminare è semplice. Configurare la verifica preliminare, aprirla nell’ambiente di authoring, eseguire un controllo di audit sulla pagina e la verifica preliminare esegue il resto.

1. [Configurare la verifica preliminare](./setup.md): scopri come configurare la verifica preliminare per l’istanza AEM
1. [Verifica preliminare dell’accesso](./access-preflight.md): scopri dove viene visualizzata la verifica preliminare nell’ambiente di authoring
1. [Eseguire i controlli](./audits.md): scopri come avviare un audit della verifica preliminare
1. [Risultati dell’audit e opportunità](./audit-results.md): scopri come interpretare i risultati dell’audit

## Categorie di audit della verifica preliminare

<!--
CARDS

* ./opportunities/accessibility.md
* ./opportunities/seo.md
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Preflight Accessibility Audits">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./opportunities/accessibility.md" title="Verifica preliminare dei controlli di accessibilità" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="opportunities/assets/accessibility/hero.png" alt="Verifica preliminare dei controlli di accessibilità"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./opportunities/accessibility.md" target="_blank" rel="referrer" title="Verifica preliminare dei controlli di accessibilità">Verifica preliminare dei controlli di accessibilità</a>
                    </p>
                    <p class="is-size-6">Scopri i controlli dell’accessibilità della verifica preliminare in Sites Optimizer.</p>
                </div>
                <a href="./opportunities/accessibility.md" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    Ulteriori informazioni<span class="spectrum-Button-label has-no-wrap has-text-weight-bold"></span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Preflight SEO Audits">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./opportunities/seo.md" title="Verifica preliminare dei controlli SEO" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="opportunities/assets/seo/hero.png" alt="Verifica preliminare dei controlli SEO"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./opportunities/seo.md" target="_blank" rel="referrer" title="Verifica preliminare dei controlli SEO">Verifica preliminare dei controlli SEO</a>
                    </p>
                    <p class="is-size-6">Scopri i controlli SEO della verifica preliminare in Sites Optimizer.</p>
                </div>
                <a href="./opportunities/seo.md" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    Ulteriori informazioni<span class="spectrum-Button-label has-no-wrap has-text-weight-bold"></span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->
