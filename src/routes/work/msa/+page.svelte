<script>
  import { ContentWrapper, PageSection } from "$lib";
</script>

<ContentWrapper includeTransition={false}>
  <h1 class="small">Maryland State Archives</h1>

  <PageSection title="Legacy Of Slavery In Maryland Program">
    <p>
      Note: any text on these websites that contain references to racial
      discrimination was not curated by me, but curated by the Maryland State
      Archives full-time research staff.
    </p>
    <h3>Design</h3>
    <p>
      While I worked at the Maryland State Archives, my work was focused
      originally on auditing and remediating ADA/WCAG violations in the Maryland
      State Art Collection. However, after finishing with that task quite
      quickly, I was put onto the design team.
    </p>
    <p>
      I was first tasked with developing the new look for the Legacy of Slavery
      in Maryland Program, which was a website that needed a serious facelift. I
      first started with developing a component registry as a first page,
      developing a template for cards, a navigation bar, and plenty of more
      required items like buttons and links.
    </p>
    <img
      class="w-full p-8"
      alt="light theme of the LOSIM home page"
      src="/media/msa/home-light.png"
    />
    <img
      class="w-full p-8"
      alt="dark theme of the LOSIM home page"
      src="/media/msa/home-dark.png"
    />
    <p>
      A lot of my color choices were based around weathered paper, with both the
      cream background and typography meant to resemble a typewriter feel. I
      wanted the site to have a designed feeling of reflection, where users felt
      that the site wanted them to slow down and read.
    </p>
    <p>
      In dark mode, a different tone is taken. I wanted to focus a lot more on
      the current history of Maryland, with a focus on Baltimore's widely-known
      bird, the Oriole. The dark theme is easier on the eyes, however with the
      accents of orange and same typography still make the site feel old without
      it being technologically old.
    </p>
    <img
      class="w-full p-8"
      alt="dark theme of the LOSIM home page"
      src="/media/msa/alt-home-dark.png"
    />
    <p>
      Some parts of the website inflict a different kind of wound, one that
      should make the reader feel the anger and guilt of what occurred. The
      Maryland Reparations Commission is focused on doing just that: advocating
      for change.
    </p>
    <p>
      I took inspiration from the <a
        href="https://lynchinginamerica.eji.org/report/"
      >
        Equal Justice Initiative
      </a> for color scheme, but altered it slightly to be higher contrast.
    </p>
    <h3>Some Cool Tech</h3>
    <h4 class="scopeone text-4xl pb-4">Shared Web Worker Component System</h4>
    <p>
      When I was developing LOSIM, I came across the natural realization that
      every web developer has when working with raw HTML: why on earth can I not
      make groups of tags and reuse them?
    </p>
    <p>
      So, I came to the conclusion that I wanted to make my own system, one that
      could even beat straight injection.
    </p>
    <h5 class="scopeone text-3xl p-2">Attempt 1: Straight jQuery</h5>
    <p>
      I decided to try out a beginner approach of effectively saying, "whenever
      a component is needed at any point on the page, request it through
      fetch.". In theory, this works perfectly, especially since fetch requests
      don't take that long if the request is for small files.
    </p>
    <p>
      You wouldn't believe it: jQuery is extremely slow. And for jQuery to
      summon fetch requests was extremely slow-er.
    </p>
    <h5 class="scopeone text-3xl p-2">
      Attempt 2 (the better one): Shared Web Workers and jQuery
    </h5>
    <p>
      Now, would I recommend this approach to anyone using a modern web
      framework? Of course not, that's ridiculous. This approach is mostly
      helpful for those still using raw HTML code.
    </p>
    <p>
      First I answer the question: what is a Shared Worker? A <a
        href="https://developer.mozilla.org/en-US/docs/Web/API/SharedWorker"
      >
        SharedWorker
      </a> is essentially a way to do multithreading for web platforms, where a script
      can be loading onto a different thread and can be communicated with.
    </p>
    <p>
      What makes the multithreading so useful? Well, since the worker lives on a
      different thread, that also means it has a different stack context.
      Because of this, garbage collection on this thread runs entirely
      independently of the main site, even beyond going to a new page. What does
      this mean, people? <strong>You can store components in RAM!!!</strong>
    </p>
    <p>
      This is incredibly important! Oftentimes, when making fetch requests, your
      browser will retrieve and cache the result, and then read from the cache.
      That cache means that when a new item requests the cache, there are I/O
      operations that need to happen in order to make your component become
      available again. But, since with the Shared Worker there's never any
      garbage collection done, we can just request items through the Shared
      Worker, which will store the items in RAM. Less I/O (plus not-blocking
      operations) means the site never needs to wait for the component, instead
      just building the site while requests come through and insert them where
      needed.
    </p>
    <p>
      From my calculations, moving from Solution 1 to Solution 2, there was up
      to a 5x speed increase. Oftentimes, the site would fully load in under
      1ms, even with testing with a computer from 2010. This was a massive step
      forward.
    </p>

    <h4 class="scopeone text-4xl py-4">Interactive Canvas Map</h4>
    <p>
      This one isn't as cool, but is worth shouting out: I made a map visualizer
      component using jQuery and the canvas element.
    </p>
    <img
      class="w-full p-8"
      alt="interactive map of maryland, montgomery county highlighted"
      src="/media/msa/interactive-map.png"
    />
    <p>
      This was essentially made by making a canvas underneath the map, sized to
      the same dimensions. Then, when moving around the map, it will grab the
      area element that is currently under the mouse and draw that to the
      screen. And this works with any map and with any type of area type, so I
      thought that was pretty cool.
    </p>
  </PageSection>
  <PageSection title="Maryland State Art Collection">
    <p>
      I also worked on the <a href="https://msa.maryland.gov/msa/apc/">
        Maryland Artistic Properties Commission
      </a> redesign.
    </p>
    <img
      class="w-full p-8"
      alt="animation for the artistic properties commission home screen"
      src="/media/msa/apc-home.gif"
    />
    <img
      class="w-full p-8"
      alt="home screen for artistic properties commission"
      src="/media/msa/apc-home-only.png"
    />
    <p>
      The site's design was intended to stay incredibly simple and easy to read.
      Since the site was dedicated to the art that the state of Maryland has in
      its possession, I figured the site shouldn't try and fight that focus.
    </p>
    <img
      class="w-full p-8"
      alt="popup for Ark of Maryland on the Chesapeake Bay"
      src="/media/msa/ark-of-md-popup.png"
    />
    <p>
      I used the Bootstrap modal to create a click popup for each piece of art,
      with each entry being in a gigantic JavaScript file. I will note that you
      should not do this ever if the data is to be maintained on a consistent
      basis. However, for my internship, my managers said I should just do it
      this way so that we don't need to bog down the backend developers.
    </p>
    <p>
      I also created a search tool, which was able to use the same entries to
      find and parse roughly 2000 entries.
    </p>
    <img class="w-full p-8" alt="search page" src="/media/msa/search.png" />
  </PageSection>
</ContentWrapper>
