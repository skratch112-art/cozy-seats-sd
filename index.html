const Anthropic = require("@anthropic-ai/sdk");

exports.handler = async (event) => {
  if (event.httpMethod !== "POST") {
    return { statusCode: 405, body: "Method Not Allowed" };
  }

  const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

  const prompt = `You are a comfort seating scout for San Diego, CA. Find and rank the most comfortable places to sit at restaurants, bars, and cafes in San Diego.

Consider: booth vs chair seating, cushioning, noise levels, table spacing, lounge seating, outdoor patios, and how welcome guests feel staying a while.

Return ONLY a valid JSON array (no markdown, no code fences, no explanation) with exactly 9 spots. Each object must have:
- name (string): real establishment name
- type (string): exactly "bar", "restaurant", or "cafe"
- neighborhood (string): SD neighborhood name
- address (string): street address or cross streets
- comfortScore (number): integer 1-10
- description (string): 2-3 sentences with specific seating details
- tags (array of 4 short strings): e.g. "plush booths", "low lighting", "outdoor patio", "no rush policy"

Mix 3 bars, 3 restaurants, and 3 cafes. Mix neighborhoods. Be specific and accurate about real San Diego places.`;

  try {
    const message = await client.messages.create({
      model: "claude-opus-4-6",
      max_tokens: 1500,
      tools: [{ type: "web_search_20250305", name: "web_search" }],
      messages: [{ role: "user", content: prompt }],
    });

    const raw = message.content
      .filter((b) => b.type === "text")
      .map((b) => b.text)
      .join("");

    const match = raw.replace(/```json|```/g, "").trim().match(/\[[\s\S]*\]/);
    if (!match) return { statusCode: 500, body: JSON.stringify({ error: "Could not parse response" }) };

    const spots = JSON.parse(match[0]);

    return {
      statusCode: 200,
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ spots, scannedAt: new Date().toISOString() }),
    };
  } catch (err) {
    return {
      statusCode: 500,
      body: JSON.stringify({ error: err.message || "Scan failed" }),
    };
  }
};
