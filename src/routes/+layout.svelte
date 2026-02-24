<script lang="ts">
    import './layout.css';
    import favicon from '$lib/assets/favicon.svg';

    let { children } = $props();
    import { Navbar, NavBrand, NavLi, NavUl, NavHamburger } from "flowbite-svelte";
</script>
<Navbar>
  <NavBrand href="/">
      <span class="self-center text-xl font-semibold whitespace-nowrap dark:text-white logo-knewart">Knew <span class="art">Art</span> Gallery</span>`
  </NavBrand>
  <NavHamburger />
  <NavUl>
    <NavLi href="/">Home</NavLi>
    <NavLi href="/about">About</NavLi>
    <NavLi href="/Events">Events</NavLi>
    <NavLi href="/gallery">Gallery</NavLi>
    <NavLi href="/contact">Contact</NavLi>
  </NavUl>
</Navbar>
<svelte:head><link rel="icon" href={favicon} /></svelte:head>
{@render children()}


<style>
.logo-knewart {
  font-family: 'Arial', sans-serif; /* You can swap this for a custom font like Montserrat */
  font-size: 36px;
  letter-spacing: -1px;
  display: flex;
  align-items: center;
  text-decoration: none;
  cursor: pointer;
}

.knew {
  color: #000000; /* Black */
  font-weight: 800; /* Extra Bold */
}

.art {
  color: #FF0000; /* Red */
  font-weight: 400; /* Normal weight for contrast */
}
</style>
