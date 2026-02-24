<script lang="ts">
  import { Section, Content , Portfolio, PortfolioItem} from "flowbite-svelte-blocks";
  import { ChevronRightOutline } from "flowbite-svelte-icons";

  const portfolios = [
    {
      customer: "Alphabet Inc.",
      title: "Official website",
      description: "Flowbite helps you connect with friends, family and communities of people who share your interests.",
      href: "#",
      linkTitle: "View case study"
    },
    {
      customer: "Microsoft Corp.",
      title: "Management system",
      description: "Flowbite helps you connect with friends, family and communities of people who share your interests.",
      href: "#",
      linkTitle: "View case study"
    },
    {
      customer: "Adobe Inc.",
      title: "Logo design",
      description: "Flowbite helps you connect with friends, family and communities of people who share your interests.",
      href: "#",
      linkTitle: "View case study"
    }
  ];


</script>






<Section name="content">
  <Content>
    {#snippet h2()}Powering innovation at 200,000+ companies worldwide{/snippet}
    <p class="mb-4 font-light">Track work across the enterprise through an open, collaborative platform. Link issues across Jira and ingest data from other software development tools, so your IT support and operations teams have richer contextual information to rapidly respond to requests, incidents, and changes.</p>
    <p class="mb-4 font-medium">Deliver great service experiences fast - without the complexity of traditional ITSM solutions.Accelerate critical development work, eliminate toil, and deploy changes with ease.</p>
    <a href="/" class="text-primary-600 hover:text-primary-800 dark:text-primary-500 dark:hover:text-primary-700 inline-flex items-center font-medium">
      Learn more
      <ChevronRightOutline class="mt-0.5 ml-2" size="md" />
    </a>
  </Content>
</Section>


<Section name="portfolio" sectionClass="bg-white dark:bg-gray-900 antialiased">
  <Portfolio title="Our work" subtitle="Crafted with skill and care to help our clients grow their business!">
    {#each portfolios as item}
      <PortfolioItem {item} />
    {/each}
  </Portfolio>
</Section>

