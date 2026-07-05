/*
  JUICE HAVAN QUICK EDIT FILE
  This is the main file you will update each week.
  Change flavor names, ingredients, benefits, social links, pickup info, and images here.
*/

const siteData = {
  businessName: "Juice Havan",
  logo: "assets/juice-havan-logo.png",

  hero: {
    eyebrow: "Fresh pressed • Small batches • Weekend drops",
    title: "Drink better. Feel better. Tap into Juice Havan.",
    text: "Pre-order this weekend’s fresh juice lineup, view new drops, and stay locked in with recipe giveaways and wellness posts.",
    image: "assets/spring-collection.png"
  },

  strip: ["Real fruit", "No shortcuts", "Limited batches", "Made fresh"],

  menu: {
    eyebrow: "This weekend",
    title: "Weekend Juice Menu",
    intro: "Simple ingredients with a purpose — fuel, hydrate, reset, and wind down.",
    items: [
      {
        name: "Sunrise",
        ingredients: "Papaya • Pineapple • Apple",
        benefits: ["Natural energy", "Vitamin C support", "Bright tropical flavor"],
        colorClass: "sunrise"
      },
      {
        name: "Springtime",
        ingredients: "Cucumber • Melon • Mint",
        benefits: ["Hydration", "Cooling reset", "Light and refreshing"],
        colorClass: "spring"
      },
      {
        name: "Sunset",
        ingredients: "Orange • Apple • Mango",
        benefits: ["Smooth sweetness", "Immune support", "End-of-day vibe"],
        colorClass: "sunset"
      },
      {
        name: "Moonlight Detox",
        ingredients: "Apple • Cucumber • Pineapple • Mint • Lemon",
        benefits: ["Night reset", "Digestion support", "Clean calm finish"],
        colorClass: "moon"
      }
    ]
  },

  preorder: {
    text: "Use this form for now. When you’re ready, connect it to Shopify, Square, Google Forms, or your email inbox.",
    pickupNotice: "Update pickup location, prices, and bottle count here inside js/site-data.js.",
    contactLine: "Send this message to Juice Havan to reserve your bottles."
  },

  socialLinks: [
    { name: "Instagram", handle: "@juicehavan", url: "#" },
    { name: "Facebook", handle: "Weekend drops + event updates", url: "#" },
    { name: "TikTok", handle: "Recipes, behind the scenes, prep days", url: "#" }
  ],

  recipe: {
    title: "Watermelon Mango Apple Blend",
    text: "Watermelon • Mango • Apple. Hydrating, light, and perfect for a clean daily reset.",
    image: "assets/recipe-drop.png"
  }
};
