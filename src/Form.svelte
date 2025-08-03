<script lang="ts">
  import "carbon-components-svelte/css/all.css";

  import {
    Form,
    FormGroup,
    Select,
    SelectItem,
    Button,
  } from "carbon-components-svelte";
  import { TextInput } from "carbon-components-svelte";
  import { Link } from "carbon-components-svelte";

  let username = ""
    function handleNext() {
    if (!username.trim()) {
      alert("Please enter your username");
      return;
    }
    // TODO: navigate to password step / submit
    alert("Next clicked: " + username);
  }

  function handlePasskey () {
    alert ("passkey");
  }
</script>

<main class="bg-black" id="cover">
  <div class="bg-[#1e1e1e] text-white p-8 rounded-md w-full max-w-[600px] p-8">
    <!-- Logo + Title -->
    <div class="flex items-center mb-24">
      <div class="bg-[#3d70b2] text-white font-bold rounded mr-3">JW.ORG</div>
      <h1 class="text-2xl font-light">Log In</h1>
    </div>

    <!-- Form -->
    <div>
      <div class="p-2">
        <TextInput
          bind:value={username}
          id="username"
          labelText="Username"
          placeholder="Enter your username"
          class="p-4 rounded"
        />
      </div>

        <Link size="sm" href="https://www.carbondesignsystem.com/">forgot Username?</Link>

      <div class="p-4">
        <Button
          type="submit"
          kind="primary"
          on:click={handleNext}
        >
          Next
        </Button>
      </div>


        <!-- Divider OR -->
        <div class="relative my-6 text-[#999] text-sm ">
          <span class="bg-[#1e1e1e] px-3">OR</span>
        </div>

        <Button
          kind="primary"
          class="border-[#78a9ff] text-[#78a9ff] w-full"
          on:click={handlePasskey}
        >
          Use a Passkey to Log In
        </Button>
    </div>
  </div>

</main>
 <div class="ml-2">
  <p>do you need an account?</p>
        <Button
          kind="primary"
          class=""
          on:click={handlePasskey}
        >
          Use a Passkey to Log In
        </Button>
 </div>

<style>
 .p-8 { padding: 2rem; }
 .p-4 { margin-bottom: 1rem; margin-top: 1rem; width: 20px; text-align: center;}
 .p-2{ padding-top: 1rem; padding-bottom: 0.5rem;}
 .mr-3 {padding: 5px;}
 .w-full { width: 100%;}
 .my-6 {margin-top: 0.5rem; margin-bottom: 0.9rem;}
 .ml-2{display: block; margin: 0 500px; margin-top: -80px; }
  .bg-black {
    padding: 30px;
    padding-bottom: 0;
    min-height: 100vh;
    display: flex;
    justify-content:center; 
    place-items:center 
  }
  
</style>