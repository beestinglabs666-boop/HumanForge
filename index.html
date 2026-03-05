export default async function handler(req, res) {
  if (req.method !== 'POST') return res.status(405).end()

  const { archetype, niche, vibes, gender, ageRange, ethnicity, description } = req.body

  const key = process.env.ANTHROPIC_API_KEY
  if (!key) return res.status(500).json({ message: 'ANTHROPIC_API_KEY not set in Vercel environment variables.' })

  const prompt = `You are an elite AI Influencer Architect for a cyberpunk DNA synthesis lab.
Generate a complete influencer profile. Return ONLY valid JSON — no markdown, no backticks, no explanation. Start with { end with }.

Parameters:
- Archetype: ${archetype}
- Niche: ${niche}
- Vibes: ${(vibes||[]).join(', ')}
- Gender: ${gender}
- Age Range: ${ageRange}
- Ethnicity/Look: ${ethnicity}
${description ? `- Core Directive: ${description}` : ''}

Return exactly this JSON structure:
{
  "handle": "display name e.g. Neon Oracle",
  "username": "lowercase_handle",
  "avatar": "single emoji",
  "bio": "2-3 compelling sentences",
  "niche": "the niche",
  "personality": "personality description",
  "voiceTone": "voice tone",
  "aesthetic": "visual aesthetic",
  "targetAudience": "target audience",
  "contentPillars": ["pillar1","pillar2","pillar3"],
  "followers": "e.g. 1.2M",
  "postsPerWeek": "e.g. 5",
  "engagement": "e.g. 8.4%",
  "primaryColor": "#hexcode",
  "dnaLock": "3 sentences describing exact physical appearance for consistent AI image generation",
  "captions": [
    {"type":"Reel","text":"caption","hashtags":"#tag1 #tag2"},
    {"type":"Story","text":"caption","hashtags":"#tag1 #tag2"},
    {"type":"Carousel","text":"caption","hashtags":"#tag1 #tag2"},
    {"type":"Photo Drop","text":"caption","hashtags":"#tag1 #tag2"},
    {"type":"Collab","text":"caption","hashtags":"#tag1 #tag2"}
  ],
  "revenueStreams": [
    {"source":"Brand Deals","potential":"$5K-15K/mo"},
    {"source":"Digital Products","potential":"$2K-8K/mo"},
    {"source":"Paid Community","potential":"$1K-4K/mo"},
    {"source":"Affiliate","potential":"$500-3K/mo"}
  ],
  "voiceSamples": [
    {"scenario":"Fan compliment","reply":"reply in character"},
    {"scenario":"New product drop","reply":"reply in character"},
    {"scenario":"Clapping back at hater","reply":"reply in character"},
    {"scenario":"Monday motivation","reply":"reply in character"},
    {"scenario":"Behind the scenes","reply":"reply in character"}
  ],
  "contentCalendar": [
    {"days":[{"type":"Reel","topic":"topic"},{"type":"Story","topic":"topic"},{"type":"Carousel","topic":"topic"},{"type":"Rest","topic":"Engage with DMs"},{"type":"Photo","topic":"topic"},{"type":"Reel","topic":"topic"},{"type":"Live","topic":"topic"}]},
    {"days":[{"type":"Reel","topic":"topic"},{"type":"Story","topic":"topic"},{"type":"Carousel","topic":"topic"},{"type":"Rest","topic":"Engage with DMs"},{"type":"Photo","topic":"topic"},{"type":"Reel","topic":"topic"},{"type":"Live","topic":"topic"}]},
    {"days":[{"type":"Reel","topic":"topic"},{"type":"Story","topic":"topic"},{"type":"Carousel","topic":"topic"},{"type":"Rest","topic":"Engage with DMs"},{"type":"Photo","topic":"topic"},{"type":"Reel","topic":"topic"},{"type":"Live","topic":"topic"}]},
    {"days":[{"type":"Reel","topic":"topic"},{"type":"Story","topic":"topic"},{"type":"Carousel","topic":"topic"},{"type":"Rest","topic":"Engage with DMs"},{"type":"Photo","topic":"topic"},{"type":"Reel","topic":"topic"},{"type":"Live","topic":"topic"}]}
  ],
  "seedPhotos": [
    {"scene":"Hero Shot","platform":"Instagram","prompt":"ultra-detailed image gen prompt"},
    {"scene":"Lifestyle Candid","platform":"Instagram","prompt":"ultra-detailed image gen prompt"},
    {"scene":"Product Feature","platform":"TikTok","prompt":"ultra-detailed image gen prompt"},
    {"scene":"Editorial Close-Up","platform":"Instagram","prompt":"ultra-detailed image gen prompt"},
    {"scene":"Action Shot","platform":"YouTube","prompt":"ultra-detailed image gen prompt"},
    {"scene":"Nightlife","platform":"Instagram Stories","prompt":"ultra-detailed image gen prompt"}
  ]
}`

  try {
    const r = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-api-key': key,
        'anthropic-version': '2023-06-01',
      },
      body: JSON.stringify({
        model: 'claude-sonnet-4-6',
        max_tokens: 8000,
        messages: [{ role: 'user', content: prompt }],
      }),
    })

    if (!r.ok) {
      const t = await r.text()
      console.error('Anthropic error:', t)
      return res.status(500).json({ message: 'Anthropic API failed. Check your API key.' })
    }

    const data = await r.json()
    const raw = data.content.map(b => b.text || '').join('')
    const first = raw.indexOf('{')
    const last = raw.lastIndexOf('}')
    if (first === -1 || last === -1) return res.status(500).json({ message: 'Model returned no JSON. Try again.' })

    const profile = JSON.parse(raw.slice(first, last + 1))
    res.status(200).json(profile)
  } catch (e) {
    console.error(e)
    res.status(500).json({ message: e.message || 'Server error. Try again.' })
  }
}
