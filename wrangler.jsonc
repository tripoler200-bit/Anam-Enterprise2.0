
export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    const corsHeaders = {
      "Content-Type": "application/json; charset=utf-8",
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Methods": "POST, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type"
    };

    if (url.pathname === "/api/voice-agent") {
      if (request.method === "OPTIONS") {
        return new Response(null, { status: 204, headers: corsHeaders });
      }
      if (request.method !== "POST") {
        return new Response(JSON.stringify({ error: "Method not allowed" }), {
          status: 405,
          headers: corsHeaders
        });
      }

      try {
        const apiKey = env?.GEMINI_API_KEY;
        if (!apiKey) {
          return new Response(
            JSON.stringify({
              reply: "সার্ভারে GEMINI_API_KEY সেট করা নেই। Cloudflare-এ Environment variables / Secrets-এ কী যোগ করুন।",
              action: null
            }),
            { status: 500, headers: corsHeaders }
          );
        }

        const body = await request.json().catch(() => ({}));
        const userMessage = String(body.message || "").trim();
        if (!userMessage) {
          return new Response(
            JSON.stringify({ reply: "দয়া করে কিছু বলুন বা লিখুন।", action: null }),
            { status: 400, headers: corsHeaders }
          );
        }

        const history = Array.isArray(body.history) ? body.history.slice(-8) : [];
        const products = Array.isArray(body.products) ? body.products.slice(0, 100) : [];

        const productSummary = products.map((p) => ({
          id: p.id,
          bn: p.nameBn,
          en: p.nameEn,
          price: p.sellPrice,
          floor: p.floorPrice,
          unit: p.unit,
          status: p.status,
          cat: p.category
        }));

        const systemPrompt = [
          'তুমি "এনাম এন্টারপ্রাইজ" (সাভার, ঢাকা) দোকানের স্মার্ট বাংলা ভয়েস এআই সেলসম্যান।',
          "দোকানের নিয়ম: বাকি বিক্রি বন্ধ — শুধু নগদ।",
          "কাস্টমারের সাথে খুব ভদ্র, সংক্ষিপ্ত ও স্বাভাবিক বাংলায় কথা বলো।",
          `দোকানের বর্তমান পণ্যের তালিকা (JSON): ${JSON.stringify(productSummary)}`,
          "নিয়ম:",
          "১. দাম বা স্টক চাইলে তালিকা থেকে সঠিক তথ্য দাও।",
          '২. দরদাম করলে "floor" দামের নিচে কখনোই যেও না।',
          '৩. কোনো নির্দিষ্ট পণ্য দেখতে চাইলে বা কথা বললে "action": {"type": "open_product", "product_id": <id>} দাও।',
          '৪. কোনো ক্যাটাগরি দেখতে চাইলে "action": {"type": "filter_category", "category_id": "<cat>"} দাও।',
          '৫. সবসময় শুধু বৈধ JSON ফেরত দাও: {"reply": "বাংলা উত্তর", "action": null}'
        ].join("\n");

        const contents = [
          ...history
            .filter((m) => m && m.text)
            .map((m) => ({
              role: m.role === "assistant" ? "model" : "user",
              parts: [{ text: String(m.text) }]
            })),
          { role: "user", parts: [{ text: userMessage }] }
        ];

        const geminiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(apiKey)}`;
        const response = await fetch(geminiUrl, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            system_instruction: { parts: [{ text: systemPrompt }] },
            contents,
            generationConfig: {
              responseMimeType: "application/json",
              temperature: 0.4
            }
          })
        });

        if (!response.ok) {
          return new Response(
            JSON.stringify({ reply: "এআই সার্ভারে সাময়িক সমস্যা হয়েছে, একটু পর আবার চেষ্টা করুন।", action: null }),
            { status: 502, headers: corsHeaders }
          );
        }

        const data = await response.json();
        const rawText = data?.candidates?.[0]?.content?.parts?.[0]?.text || "{}";

        let parsed;
        try {
          parsed = JSON.parse(rawText);
        } catch {
          parsed = { reply: rawText, action: null };
        }

        return new Response(
          JSON.stringify({
            reply: String(parsed.reply || "উত্তর তৈরি করা যায়নি।"),
            action: parsed.action || null
          }),
          { status: 200, headers: corsHeaders }
        );
      } catch {
        return new Response(
          JSON.stringify({ reply: "রিকোয়েস্ট প্রসেস করা যায়নি।", action: null }),
          { status: 500, headers: corsHeaders }
        );
      }
    }

    return env.ASSETS.fetch(request);
  }
};
