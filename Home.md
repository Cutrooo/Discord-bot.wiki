const Discord = require("discord.js")
const client = new Discord.Client(
    { intents: ["GUILDS", "GUILD_MEMBERS", "GUILD_MESSAGES"] }
)

client.login("")

client.on("guildMemberAdd", member => {
    if (member.user.bot) return
    var embed = new Discord.MessageEmbed()
        .setDescription(`Ciao ${member.toString()}, benvenuto nel server!`)
        .setColor("GREEN")
        .setThumbnail("")//image to put
  
  })
   
By ! Cutrooo. ♰#9999
