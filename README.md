# api-keyfrom fastapi import FastAPI, HTTPException, Header, Depends
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from typing import Optional
import httpx
from bs4 import BeautifulSoup
from ddgs import DDGS
import re
import os

VALID_API_KEY = os.getenv(
    "API_KEY",
    "lv-pow-ZgREL7Pd-y5whqKwFEajKKEQrQvz8vn1Cc82dQA1f2AnNq2BPUPoN63_bXStSb5e"
)

app = FastAPI(title="Homemade Powerful API", version="1.0.0")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


def verify_key(x_api_key: Optional[str] = Header(None)):
    if not x_api_key or x_api_key != VALID_API_KEY:
        raise HTTPException(status_code=401, detail="Invalid or missing API key")
    return x_api_key


class SearchRequest(BaseModel):
    query: str
    max_results: int = 5


class FetchRequest(BaseModel):
    url: str


@app.get("/")
def home():
    return {"message": "Homemade Powerful API is running"}


@app.get("/health")
def health():
    return {"status": "ok"}


@app.post("/search")
def search(req: SearchRequest, api_key: str = Depends(verify_key)):
    max_results = min(max(req.max_results, 1), 10)
    with DDGS() as ddgs:
        results = list(ddgs.text(req.query, max_results=max_results))
    return {
        "success": True,
        "query": req.query,
        "results": [
            {"title": r.get("title"), "link": r.get("href"), "snippet": r.get("body")}
            for r in results
        ],
    }


@app.post("/fetch")
async def fetch_page(req: FetchRequest, api_key: str = Depends(verify_key)):
    url = req.url.strip()
    if not url.startswith(("http://", "https://")):
        url = "https://" + url
    async with httpx.AsyncClient(timeout=15.0, follow_redirects=True) as client:
        response = await client.get(
            url, headers={"User-Agent": "HomemadePowerfulAPI/1.0"}
        )
        response.raise_for_status()
    soup = BeautifulSoup(response.text, "lxml")
    for tag in soup(["script", "style", "nav", "footer", "header", "aside", "form"]):
        tag.decompose()
    text = re.sub(r"\n{3,}", "\n\n", soup.get_text(separator="\n", strip=True))
    if len(text) > 12000:
        text = text[:12000] + "\n\n...[truncated]"
    return {
        "success": True,
        "url": str(response.url),
        "title": soup.title.string.strip() if soup.title and soup.title.string else None,
        "text": text,
    }
