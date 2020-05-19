# Overview

I've started making some test programs using cheerio.js and node.js. This code wouldn't work without the necessary libraires.

'''js=
const request = require("request");
const cheerio = require("cheerio");
const fs = require("fs");

const url = "https://www.volunteertoronto.ca/networking/search_results.asp?__ASPVIEWSTATE=9ea90c9683ed6016afcc8c19361a2dbef440a861770900e2d672d8bb76372197b4a6697ac468f8e5bfa2203dfd66f00c590663bfebefc93f529136f8a625d7b7a7f8f8e990d6ad03f14a6e88b0e767cea29620aa6811712017af7377506c157b9704dd66d6875cf529346239ab808a2e3ee4774ee1793bc984a7339819adc5d647011b5857100677f4434609dc2d4092efb2f465f3a25fedb31ef2cca35bfe904889eef86be62caa1c525f865ee9872d1705f0b18a843f921ab695ce117a3aaf56b6dd9f0ab2b02de358d044fdde9e1874c557beea25ff5538ba0d85f490b869df4876ef995b0fb36f6183306eca09a8b0531d020b10c429b6a8428b482f4bfb45c56ca9f8ccc26a677ba76067";

request(url, (err, res, body) => {
  if (!err && res.statusCode === 200) {
    const $ = cheerio.load(body);
    let posts = [];

    $(".post-outer-container").each((i, el) => {
      const title = $(el)
        .find(".post-title a")
        .text();

      const body = $(el)
        .find(".snippet-item")
        .text()
        .replace(/\n/g, "");

      const post = {
        id: i,
        title,
        body
      };

      posts.push(post);
    });

    createJson(posts);
  }
});

const createJson = posts => {
  fs.writeFileSync("posts.json", JSON.stringify(posts));
  console.log("Success!");
};
'''

I am starting to get the hang of web scraping using Cheerio.js and Node.js