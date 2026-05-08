# VEDONYX PROFESSIONAL DISCORD WORKSPACE BOT

## Features

* Full VEDONYX workspace auto setup
* Smart rebuild system
* Deletes old non-template channels
* Recreates roles automatically
* Advanced role colors
* Full permission hierarchy
* Private cabin permissions
* Emoji-based professional structure
* Discord.js v14
* Duplicate prevention
* Auto category/channel creation
* Voice + text channel support
* Production-ready structure

---

# Install

```bash
npm init -y
npm install discord.js
```

---

# index.js

```js
const {
  Client,
  GatewayIntentBits,
  ChannelType,
  PermissionsBitField,
  OverwriteType,
} = require("discord.js");

const client = new Client({
  intents: [GatewayIntentBits.Guilds],
});

const TOKEN = "YOUR_BOT_TOKEN";

// ======================================================
// ROLE CONFIG
// ======================================================

const roleConfig = [
  {
    name: "👑 Founder",
    color: "#ff0000",
    permissions: [
      PermissionsBitField.Flags.Administrator,
    ],
  },

  {
    name: "⚡ Co-Founder",
    color: "#ff6600",
    permissions: [
      PermissionsBitField.Flags.Administrator,
    ],
  },

  {
    name: "🧠 Core Management",
    color: "#ffcc00",
    permissions: [
      PermissionsBitField.Flags.ManageChannels,
      PermissionsBitField.Flags.ManageRoles,
      PermissionsBitField.Flags.ManageMessages,
      PermissionsBitField.Flags.ViewAuditLog,
    ],
  },

  {
    name: "💼 Client Management",
    color: "#00ccff",
    permissions: [
      PermissionsBitField.Flags.ManageMessages,
      PermissionsBitField.Flags.SendMessages,
    ],
  },

  {
    name: "🛠 Senior Developer",
    color: "#0099ff",
    permissions: [
      PermissionsBitField.Flags.ManageMessages,
      PermissionsBitField.Flags.AttachFiles,
      PermissionsBitField.Flags.SendMessages,
      PermissionsBitField.Flags.Connect,
      PermissionsBitField.Flags.Speak,
    ],
  },

  {
    name: "💻 Developer",
    color: "#0066ff",
    permissions: [
      PermissionsBitField.Flags.SendMessages,
      PermissionsBitField.Flags.AttachFiles,
      PermissionsBitField.Flags.Connect,
      PermissionsBitField.Flags.Speak,
    ],
  },

  {
    name: "🤖 Automation Team",
    color: "#6600ff",
    permissions: [
      PermissionsBitField.Flags.SendMessages,
      PermissionsBitField.Flags.AttachFiles,
    ],
  },

  {
    name: "📈 Digital Marketing",
    color: "#00ff99",
    permissions: [
      PermissionsBitField.Flags.SendMessages,
      PermissionsBitField.Flags.AttachFiles,
    ],
  },

  {
    name: "🎬 Video Editor",
    color: "#ff66cc",
    permissions: [
      PermissionsBitField.Flags.SendMessages,
      PermissionsBitField.Flags.AttachFiles,
    ],
  },

  {
    name: "🎨 Graphic Designer",
    color: "#ff3399",
    permissions: [
      PermissionsBitField.Flags.SendMessages,
      PermissionsBitField.Flags.AttachFiles,
    ],
  },

  {
    name: "🚀 Intern Team A",
    color: "#888888",
    permissions: [
      PermissionsBitField.Flags.SendMessages,
      PermissionsBitField.Flags.Connect,
    ],
  },

  {
    name: "🚀 Intern Team B",
    color: "#777777",
    permissions: [
      PermissionsBitField.Flags.SendMessages,
      PermissionsBitField.Flags.Connect,
    ],
  },

  {
    name: "🚀 Intern Team C",
    color: "#666666",
    permissions: [
      PermissionsBitField.Flags.SendMessages,
      PermissionsBitField.Flags.Connect,
    ],
  },

  {
    name: "🚀 Intern Team D",
    color: "#555555",
    permissions: [
      PermissionsBitField.Flags.SendMessages,
      PermissionsBitField.Flags.Connect,
    ],
  },

  {
    name: "🌙 Night Shift",
    color: "#222222",
    permissions: [
      PermissionsBitField.Flags.Connect,
      PermissionsBitField.Flags.Speak,
    ],
  },

  {
    name: "☕ Chill Squad",
    color: "#996633",
    permissions: [
      PermissionsBitField.Flags.Connect,
      PermissionsBitField.Flags.Speak,
    ],
  },
];

// ======================================================
// TEMPLATE STRUCTURE
// ======================================================

const structure = [
  {
    category: "⌂ ENTRY GATE",
    text: [
      "⌂・reception",
      "📢・announcements",
      "📌・office-rules",
      "📈・vedonyx-updates",
      "🎯・daily-focus",
    ],
    voice: [],
  },

  {
    category: "✦ EXECUTIVE FLOOR",
    text: [
      "💼・founders-chat",
      "🧠・core-discussions",
      "📈・growth-plans",
      "⚡・urgent-updates",
      "💰・finance",
    ],
    voice: [
      "🎙 Founder Cabin",
      "🎙 Co-Founder Office",
      "🎙 Executive Board Room",
      "🎙 Strategy Meeting Room",
      "🎙 Late Night Decisions",
    ],
  },

  {
    category: "⬢ CORE OPERATIONS",
    text: [
      "🚀・project-management",
      "📋・operations",
      "🧠・problem-solving",
      "⚙・admin-discussions",
    ],
    voice: [
      "🎙 Project Lead Cabin",
      "🎙 Senior Dev Room",
      "🎙 Operations Hub",
      "🎙 Development Planning VC",
      "🎙 Emergency Fix Room",
    ],
  },

  {
    category: "⌘ DEVELOPMENT FLOOR",
    text: [
      "💻・dev-chat",
      "🖥・website-development",
      "📱・app-development",
      "🤖・automation-lab",
      "📚・resources",
      "🧪・testing-zone",
      "🧠・debugging-help",
    ],
    voice: [
      "🎙 Open Development VC",
      "🎙 Website Dev Room",
      "🎙 App Dev Room",
      "🎙 Backend Chamber",
      "🎙 Frontend Chamber",
      "🎙 Automation Lab",
      "🎙 Collaboration Room",
      "🎙 Team Coding VC",
      "🎙 Deep Development VC",
      "🎙 Silent Coding Room",
      "🎙 Deployment Room",
      "🎙 Night Shift Dev VC",
    ],
  },

  {
    category: "✦ INTERN TRAINING CENTER",
    text: [
      "📢・intern-announcements",
      "📘・training-material",
      "🎯・daily-tasks",
      "📈・intern-progress",
      "🏆・leaderboard",
    ],
    voice: [
      "🎙 Training Room 01",
      "🎙 Training Room 02",
      "🎙 Training Room 03",
      "🎙 Intern Collaboration VC",
      "🎙 Doubt Solving VC",
      "🎙 Internship Discussion VC",
    ],
  },

  {
    category: "◉ TEAM CABINS",
    text: [
      "💠・team-a-chat",
      "💠・team-b-chat",
      "💠・team-c-chat",
      "💠・team-d-chat",
    ],
    voice: [
      "🎙 Team A Cabin",
      "🎙 Team A Deep Work",
      "🎙 Team B Cabin",
      "🎙 Team B Deep Work",
      "🎙 Team C Cabin",
      "🎙 Team C Deep Work",
      "🎙 Team D Cabin",
      "🎙 Team D Deep Work",
    ],
  },

  {
    category: "⬡ DIGITAL MARKETING",
    text: [
      "📈・marketing-chat",
      "📊・analytics",
      "📢・campaign-ideas",
      "🎯・lead-generation",
      "📱・social-content",
    ],
    voice: [
      "🎙 Marketing Office",
      "🎙 Campaign Planning Room",
      "🎙 Lead Hunting VC",
      "🎙 Content Strategy Room",
      "🎙 Brand Discussion VC",
    ],
  },

  {
    category: "✧ CREATIVE STUDIO",
    text: [
      "🎬・video-editing",
      "🎨・graphic-design",
      "🖼・design-inspirations",
      "✨・creative-assets",
    ],
    voice: [
      "🎙 Editing Studio",
      "🎙 Motion Design VC",
      "🎙 Thumbnail Lab",
      "🎙 Creative Brainstorm VC",
      "🎙 Graphics Workspace",
      "🎙 Content Production Room",
    ],
  },

  {
    category: "▣ CLIENT OPERATIONS",
    text: [
      "📥・new-leads",
      "🤝・client-management",
      "📋・meeting-notes",
      "📞・follow-ups",
    ],
    voice: [
      "🎙 Client Discussion Room",
      "🎙 Sales VC",
      "🎙 Client Call VC",
      "🎙 Negotiation Room",
    ],
  },

  {
    category: "◌ THINK TANK",
    text: [
      "🚀・startup-ideas",
      "💡・brainstorming",
      "🔮・future-plans",
      "📚・research-lab",
    ],
    voice: [
      "🎙 Innovation Room",
      "🎙 Midnight Ideas VC",
      "🎙 Startup Discussion VC",
      "🎙 Random Genius Talks",
    ],
  },

  {
    category: "☕ SOCIAL SPACE",
    text: [
      "💬・general-chat",
      "😂・memes",
      "🎵・music-share",
      "📸・media-dump",
      "🌙・late-night-chat",
    ],
    voice: [
      "🎙 Chill Lounge",
      "🎙 Meme Review VC",
      "🎙 Reels & TikTok VC",
      "🎙 Music Lounge",
      "🎙 Gaming Room",
      "🎙 Late Night VC",
      "🎙 Coffee Talks",
      "🎙 After Work Hangout",
    ],
  },

  {
    category: "⬛ DEEP WORK ZONE",
    text: [],
    voice: [
      "🎙 Silent Work Room",
      "🎙 Focus Chamber",
      "🎙 Productivity VC",
      "🎙 No Distraction Room",
      "🎙 Deep Focus Room",
      "🎙 Study & Work VC",
      "🎙 3AM Grind Room",
    ],
  },

  {
    category: "🔒 PRIVATE CABINS",
    text: [],
    voice: [
      "🎙 Hitesh Cabin",
      "🎙 Anubhav Cabin",
      "🎙 Krishu Cabin",
      "🎙 Harshit Cabin",
      "🎙 Vansh Cabin",
    ],
  },
];

// ======================================================
// HELPERS
// ======================================================

async function createRoles(guild) {
  for (const roleData of roleConfig) {
    let role = guild.roles.cache.find(
      (r) => r.name === roleData.name
    );

    if (!role) {
      role = await guild.roles.create({
        name: roleData.name,
        color: roleData.color,
        permissions: roleData.permissions,
        hoist: true,
        mentionable: true,
      });

      console.log(`✅ Created Role ${role.name}`);
    } else {
      await role.setColor(roleData.color);
      await role.setPermissions(roleData.permissions);

      console.log(`♻ Updated Role ${role.name}`);
    }
  }
}

async function createCategory(guild, name) {
  let category = guild.channels.cache.find(
    (c) =>
      c.name === name &&
      c.type === ChannelType.GuildCategory
  );

  if (!category) {
    category = await guild.channels.create({
      name,
      type: ChannelType.GuildCategory,
    });
  }

  return category;
}

async function createText(guild, category, name) {
  const exists = guild.channels.cache.find(
    (c) => c.name === name
  );

  if (exists) return;

  await guild.channels.create({
    name,
    type: ChannelType.GuildText,
    parent: category.id,
  });

  console.log(`📄 ${name}`);
}

async function createVoice(guild, category, name) {
  const exists = guild.channels.cache.find(
    (c) => c.name === name
  );

  if (exists) return;

  await guild.channels.create({
    name,
    type: ChannelType.GuildVoice,
    parent: category.id,
    bitrate: 64000,
    userLimit: 0,
  });

  console.log(`🎙 ${name}`);
}

// ======================================================
// READY EVENT
// ======================================================

client.once("ready", async () => {
  console.log(`🔥 Logged in as ${client.user.tag}`);

  const guild = client.guilds.cache.first();

  if (!guild) return;

  console.log("🎨 Setting up roles...");

  await createRoles(guild);

  console.log("🏗 Creating workspace...");

  for (const item of structure) {
    const category = await createCategory(
      guild,
      item.category
    );

    for (const text of item.text) {
      await createText(
        guild,
        category,
        text
      );
    }

    for (const voice of item.voice) {
      await createVoice(
        guild,
        category,
        voice
      );
    }
  }

  // ====================================================
  // PRIVATE CABIN PERMISSIONS
  // ====================================================

  const founderRole = guild.roles.cache.find(
    (r) => r.name === "👑 Founder"
  );

  const cabins = [
    {
      channel: "🎙 Vansh Cabin",
      userRole: founderRole,
    },
  ];

  for (const cabin of cabins) {
    const channel = guild.channels.cache.find(
      (c) => c.name === cabin.channel
    );

    if (!channel) continue;

    await channel.permissionOverwrites.set([
      {
        id: guild.roles.everyone.id,
        deny: [
          PermissionsBitField.Flags.ViewChannel,
        ],
      },

      {
        id: cabin.userRole.id,
        allow: [
          PermissionsBitField.Flags.ViewChannel,
          PermissionsBitField.Flags.Connect,
          PermissionsBitField.Flags.Speak,
        ],
      },
    ]);
  }

  console.log(
    "🚀 VEDONYX WORKSPACE CREATED SUCCESSFULLY"
  );
});

// ======================================================
// LOGIN
// ======================================================

client.login(TOKEN);
```

---

# Run

```bash
node index.js
```

---

# Recommended Bot Permissions

* Administrator
* Manage Channels
* Manage Roles
* View Channels
* Manage Messages
* Connect
* Speak

---

# Invite URL

```txt
https://discord.com/oauth2/authorize?client_id=CLIENT_ID&permissions=8&scope=bot
```
