const { default: makeWASocket, useMultiFileAuthState, DisconnectReason, fetchLatestBaileysVersion } = require('@whiskeysockets/baileys');
const pino = require('pino');
const axios = require('axios');
const fs = require('fs');

const PREFIX = '.';
const OWNER = '923XXXXXXXXX'; // Yahan apna number likhna 92 ke saath

async function start() {
    const { state, saveCreds } = await useMultiFileAuthState('./session');
    const { version } = await fetchLatestBaileysVersion();
    const sock = makeWASocket({ version, logger: pino({ level: 'silent' }), auth: state, printQRInTerminal: true, browser: ['RAJJHANA-MINI', 'Chrome', '1.0'] });

    // Pairing Code ke liye - Pehli dafa chalane pe number mango
    if (!sock.authState.creds.registered) {
        const num = process.env.NUMBER || '923XXXXXXXXX';
        setTimeout(async () => {
            let code = await sock.requestPairingCode(num);
            console.log('PAIRING CODE:', code);
        }, 3000);
    }

    sock.ev.on('creds.update', saveCreds);
    sock.ev.on('connection.update', (u) => {
        if (u.connection === 'open') console.log('✅ MINI BOT CONNECTED!');
        if (u.connection === 'close') start();
    });

    sock.ev.on('messages.upsert', async ({ messages }) => {
        const m = messages[0];
        if (!m.message || m.key.fromMe) return;
        const from = m.key.remoteJid;
        const text = m.message.conversation || m.message.extendedTextMessage?.text || '';
        if (!text.startsWith(PREFIX)) return;
        const args = text.slice(1).trim().split(' ');
        const cmd = args.shift().toLowerCase();
        const q = args.join(' ');

        const reply = (t) => sock.sendMessage(from, { text: t }, { quoted: m });

        if (cmd === 'menu' || cmd === 'help') {
            reply(`*RAJJHANA MINI BOT*\n\n.menu - Ye list\n.ping - Speed check\n.alive - Bot zinda hai?\n.yt <link> - YouTube Video Download\n.sticker - Photo ko sticker banao\n\nMade by RAJJHANA`);
        }
        if (cmd === 'ping') reply(`Pong! ⚡ Speed: ${Date.now() - m.messageTimestamp * 1000}ms`);
        if (cmd === 'alive') reply(`✅ Main Zinda Hun! MINI BOT Chal Raha Hai!`);

        // YOUTUBE DOWNLOAD - API se, Memory nahi khayega
        if (cmd === 'yt' || cmd === 'video' || cmd === 'yta') {
            if (!q) return reply('Link do bhai! Misal: .yt https://youtu.be/xxxx');
            reply('⏳ Video download ho rahi hai, thora wait...');
            try {
                // Free API
                const api = `https://api.ryzumi.vip/api/downloader/ytmp4?url=${encodeURIComponent(q)}`;
                const res = await axios.get(api);
                const data = res.data;
                const url = data?.result?.url || data?.url || data?.download;
                if (!url) return reply('❌ Video nahi mili, dosra link try karo!');
                await sock.sendMessage(from, { video: { url: url }, caption: '✅ *RAJJHANA MINI* - YouTube Video Done!' }, { quoted: m });
            } catch (e) { reply('❌ Error! API busy hai, 1 min baad try karo.'); }
        }

        if (cmd === 'sticker') {
            reply('Photo bhejo aur caption me .sticker likho!');
        }
    });
}
start();
