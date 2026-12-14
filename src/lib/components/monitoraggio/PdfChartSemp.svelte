<script lang="ts">
  import { onMount } from "svelte";
  import { nf, nf1d, nf2d, pm } from "../../utils";
  import CsvPdfButtons from "../CsvPdfButtons.svelte";
  import DataTable from "../DataTable.svelte";
  import { locale, t } from "../../utils/i18n";

  // ---HIGHCHARTS BEGIN---
  import Highcharts from "highcharts";
  import HighchartsAccessibility from "highcharts/modules/accessibility";
  HighchartsAccessibility(Highcharts);
  // ---HIGHCHARTS END---

  let response = $state({
    intestazione: {
      monitoraggio_pdf_intestazione: "",
      dat_ultimo_aggiornamento: "",
    },
    data: [],
  });
  let periodoMonitoraggio = $state("");
  let loading = $state(true);
  let numPDF = $state();

  onMount(async () => {
    const rsData = await fetch("/data/monitoraggio_pdf_intestazione.json");
    const data = await rsData.json();
    const pdfEvaluated = data[0].num_pdf_valutati;
    numPDF = nf(pdfEvaluated);

    const rs = await fetch("/data/monitoraggio_pdf_distr_errore.json");
    response = await rs.json();
    periodoMonitoraggio = pm(
      response?.intestazione?.monitoraggio_pdf_intestazione
    );
    loading = false;

    let response2;
    let pdfType;
    let perc;

    const rs2 = await fetch("/data/monitoraggio_pdf_distr_errore.json");
    response2 = await rs2.json();
    pdfType = response2?.data?.map((r) => r[`tipo_pdf_${$locale}`]);
    perc = response2?.data?.map((r) => r.percentuale);

    let allData = [];

    for (let i = 0; i < pdfType.length; i++) {
      const dataObject = {
        name: pdfType[i],
        y: Math.round(perc[i]),
        ...(i === 0 && { sliced: true }),
      };

      allData.push(dataObject);
    }

    const chart4 = Highcharts.chart({
      chart: {
        renderTo: "pieChartPDF",
        plotBackgroundColor: null,
        plotBorderWidth: null,
        plotShadow: false,
        type: "pie",
      },
      colors: ["#0066CC", "#FC552D"],
      title: { text: "" },
      plotOptions: {
        pie: {
          startAngle: 270,
          borderRadius: 0,
          borderWidth: 8,
          borderColor: "#fff",
          dataLabels: {
            format: "{point.name} {point.y}%",
          },
        },
      },
      tooltip: {
        enabled: false,
      },
      series: [
        {
          name: "",
          type: "pie",
          data: allData,
        },
      ],
    });
  });

  const columns = [
    { field: `tipo_pdf_${$locale}`, label: $t("moniPDFChart.area") },
    {
      field: "percentuale",
      label: $t("moniPDFChart.numero"),
      align: "right",
      format: (value: any) => nf1d(value) + "%",
      formatDownload: (value: any) => nf2d(value) + "%",
    },
  ];
</script>

<div class="card-box customSpacing hide-mobile pt-3 px-3">
  <div class="d-flex justify-content-between">
    <h3 class="cardTitle col-lg-8 pt-3 ps-2 ps-lg-3 d-inline-flex greyText">
      {$t("moniPDFChart.title")}
    </h3>
    <div class="pe-3 my-auto">
      {#if !loading}
        <CsvPdfButtons
          rows={response?.data}
          {columns}
          title={$t("moniPDFChart.title")}
        />
      {/if}
    </div>
  </div>
  <div class="col-lg-8">
    {#if periodoMonitoraggio}
      <div class="d-inline-block px-2 px-xl-3">
        <p class="periodoLabel mb-4">
          {$t("layout.periodoMonitoraggioPnrr")}
          <span class="periodoDate">
            {periodoMonitoraggio}
          </span>
        </p>
      </div>
    {/if}
    <p class="mb-0 pb-3 px-2 px-xl-3">
      {@html $t("moniPDFChart.chartDescrSemp", {
        break: "<br/>",
        total: numPDF,
      })}
      <br /><a
        href="/errori-semplificato#pdf"
        aria-label={$t("errPdfTable.title")}>{$t("errPdfTable.title")}</a
      >
    </p>
  </div>

  <figure class="highcharts-figure">
    <div id="pieChartPDF" style="width:100%; height:450px;"></div>
  </figure>
</div>

{#if !loading}
  <div class="show-mobile">
    <DataTable
      periodoLabelKey="layout.periodoMonitoraggioPnrr"
      {columns}
      rows={response?.data}
      title={$t("moniPDFChart.title")}
      defaultSortBy="percentuale"
      didascalia={true}
      {periodoMonitoraggio}
    >
      {#snippet didascaliaSlot()}
        <div class="didascalia">
          {@html $t("moniPDFChart.tableDescrSemp", {
            break: "<br/>",
            total: numPDF,
          })}
          <br /><a
            href="/errori-semplificato#pdf"
            aria-label={$t("errPdfTable.title")}>{$t("errPdfTable.title")}</a
          >
        </div>
      {/snippet}
    </DataTable>
  </div>
{/if}

<style>
  :global(.highcharts-credits) {
    display: none !important;
  }

  @media only screen and (max-width: 599px) {
    .hide-mobile {
      display: none;
    }
  }
  @media only screen and (min-width: 600px) {
    .show-mobile {
      display: none;
    }
  }
  @media print {
    .hide-mobile {
      display: none;
    }
  }
</style>
