---
layout: page
permalink: /publications/
title: Publications
description: Publications by categories in reversed chronological order.
years: [2027,2026,2025,2024,2023,2022,2021,2020,2019,2018,2017,2016,2015,2014,2013,2012,2011,2010,2009,2008,2007]
nav: true
nav_order: 1
---

<style>
#pub-filter {
  width: 420px;
  padding: 0.45rem 0.75rem;
  font-size: 1rem;
  border: 1px solid #ced4da;
  border-radius: 0.375rem;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
  margin-bottom: 1rem;
}

#pub-filter:focus {
  border-color: #86b7fe;
  box-shadow: 0 0 0 0.25rem rgba(13, 110, 253, 0.25);
}

#pub-filter:hover {
  border-color: #adb5bd;
}

mark.pub-highlight {
  background: #b826b8;
  color: inherit;
  padding: 0 2px;
  border-radius: 2px;
}

/* 深色标签内部的高亮，强制白底黑字，更醒目 */
*[style*="background"] mark.pub-highlight,
.badge mark.pub-highlight,
.tag mark.pub-highlight {
  background: #ffffff !important;
  color: #222 !important;
}
</style>

<input id="pub-filter" placeholder="Filter publications by conference, author, title...">

<script>
document.addEventListener('DOMContentLoaded', () => {
  const input = document.getElementById('pub-filter');
  const yearHeaders = Array.from(document.querySelectorAll('.publications h2.year'));

  const groups = [];

  yearHeaders.forEach(h2 => {
    const ol = h2.nextElementSibling;
    if (ol && ol.tagName === 'OL' && ol.classList.contains('bibliography')) {
      const lis = Array.from(ol.querySelectorAll('li'));
      lis.forEach(li => {
        li._origHtml = li.innerHTML;
      });
      groups.push({ h2, ol, lis });
    }
  });

  function escapeRegExp(str) {
    return str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  }

  function clearMarks(root) {
    root.querySelectorAll('mark.pub-highlight').forEach(mark => {
      const parent = mark.parentNode;
      parent.removeChild(mark);
      parent.normalize();
    });
  }

  function highlightTextNodes(root, regex) {
    const walker = document.createTreeWalker(root, NodeFilter.SHOW_TEXT, null);
    const textNodes = [];
    let node;

    while (node = walker.nextNode()) {
      if (node.nodeValue && regex.test(node.nodeValue)) {
        textNodes.push(node);
      }
    }

    textNodes.forEach(textNode => {
      const parent = textNode.parentNode;
      const frag = document.createDocumentFragment();
      let lastIndex = 0;
      let m;

      while ((m = regex.exec(textNode.nodeValue)) !== null) {
        if (m.index > lastIndex) {
          frag.appendChild(document.createTextNode(textNode.nodeValue.slice(lastIndex, m.index)));
        }

        const mark = document.createElement('mark');
        mark.className = 'pub-highlight';
        mark.textContent = m[0];
        frag.appendChild(mark);

        lastIndex = m.index + m[0].length;
      }

      if (lastIndex < textNode.nodeValue.length) {
        frag.appendChild(document.createTextNode(textNode.nodeValue.slice(lastIndex)));
      }

      parent.replaceChild(frag, textNode);
    });
  }

  input.oninput = () => {
    const kw = input.value.trim();

    groups.forEach(g => {
      let hasMatch = false;

      g.lis.forEach(li => {
        clearMarks(li);
        li.innerHTML = li._origHtml;
        li.style.removeProperty('display');

        if (!kw) {
          hasMatch = true;
          return;
        }

        const lowerKw = kw.toLowerCase();
        const text = li.textContent.toLowerCase();

        if (text.includes(lowerKw)) {
          hasMatch = true;

          try {
            const regex = new RegExp(escapeRegExp(kw), 'gi');
            highlightTextNodes(li, regex);
          } catch (e) {
            console.warn('Highlight error', e);
          }
        } else {
          li.style.display = 'none';
        }
      });

      g.h2.style.display = hasMatch ? '' : 'none';
      g.ol.style.display = hasMatch ? '' : 'none';
    });
  };
});
</script>

<div class="publications">
{% for y in page.years %}
  <h2 class="year">{{y}}</h2>
  <ol class="bibliography">
    {% bibliography -f papers -q @*[year={{y}}]* %}
  </ol>
{% endfor %}
</div>