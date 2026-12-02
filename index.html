<!DOCTYPE html>
<html lang="es"><head><script data-bard-client-injected="true">(function(firebaseConfig, initialAuthToken, appId) {
        window.__firebase_config = firebaseConfig;
        window.__initial_auth_token = initialAuthToken;
        window.__app_id = appId;
            })("\n{\n  \"apiKey\": \"AIzaSyCqyCcs2R2e7AegGjvFAwG98wlamtbHvZY\",\n  \"authDomain\": \"bard-frontend.firebaseapp.com\",\n  \"projectId\": \"bard-frontend\",\n  \"storageBucket\": \"bard-frontend.firebasestorage.app\",\n  \"messagingSenderId\": \"175205271074\",\n  \"appId\": \"1:175205271074:web:2b7bd4d34d33bf38e6ec7b\"\n}\n","eyJhbGciOiJSUzI1NiIsImtpZCI6IjExNjRiNzdiNDMzZDdhMDAyMWI4NjE4YjhjYTU3ZTMyZGI5MWUxMTMiLCJ0eXAiOiJKV1QifQ.eyJzdWIiOiJmaXJlYmFzZS1hZG1pbnNkay1mYnN2Y0BiYXJkLWZyb250ZW5kLmlhbS5nc2VydmljZWFjY291bnQuY29tIiwiYXVkIjoiaHR0cHM6Ly9pZGVudGl0eXRvb2xraXQuZ29vZ2xlYXBpcy5jb20vZ29vZ2xlLmlkZW50aXR5LmlkZW50aXR5dG9vbGtpdC52MS5JZGVudGl0eVRvb2xraXQiLCJ1aWQiOiIxNDI0ODEwODk0Nzc5NjE4MTE1MCIsImlzcyI6ImZpcmViYXNlLWFkbWluc2RrLWZic3ZjQGJhcmQtZnJvbnRlbmQuaWFtLmdzZXJ2aWNlYWNjb3VudC5jb20iLCJjbGFpbXMiOnsiYXBwSWQiOiJjX2YyMDcyNjk4ZTJiZmNjMTRfaW5kZXguaHRtbC01MzcifSwiZXhwIjoxNzk2MjM3NDgzLCJpYXQiOjE3OTYyMzM4ODMsImFsZyI6IlJTMjU2In0.PUiyL24LAgYy8iEQdOee29WHRZon18LCXdL-Zfb6C99pclwwSsHqnWmDKpI3QrfI418SZwC8Cq9oAdS8XLN5ss_l6zQiOXCOwaBrME3RNVBCa9EVpXahPpk7GT93VvWLUY5KSJvZDh-Hd2egHuR6UWXnx_9kfNabg086qYqUVvc2UJYwy3KgNVLU6SAl5aZsUL8A0KTFvs1jmXROeRWP_nJBN50jAL-wK9YaQnRqzSn17Mv0IKVHqfJhirN59iR5Sxxv9IThDjknRmkMiZ4-fyuuY152kYnLpyLFKxI1erHtz80jYKJAeVyRrJZ_qL-a9D-TQCbz3Rg-7uc30ReyHQ","c_f2072698e2bfcc14_index.html-537")</script><script data-bard-client-injected="true">
  document.addEventListener('input', (event) => {
    if (event.target && (event.target.isContentEditable || event.target.hasAttribute('contenteditable'))) {
      const clonedDoc = document.cloneNode(true);
      const injectedScripts = clonedDoc.querySelectorAll('[data-bard-client-injected="true"]');
      injectedScripts.forEach(el => el.remove());
      window.parent.postMessage({
        type: 'inlineEdit',
        html: '<!DOCTYPE html>\n' + clonedDoc.documentElement.outerHTML
      }, '*');
    }
  });
</script><script data-bard-client-injected="true">(function(){'use strict';window.addEventListener("message",a=>{a.data&&a.data.type==="SUPPLEMENTAL_DATA_UPDATE"&&window.dispatchEvent(new CustomEvent("supplementaldataupdate",{detail:a.data.data}))});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const SCROLL_KEYS = new Set([
    'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight',
    ' ', 'Spacebar', 'PageUp', 'PageDown', 'Home', 'End',
  ]);
  const HORIZONTAL_KEYS = new Set(['ArrowLeft', 'ArrowRight']);

  function isTextEntryTarget(target) {
    if (!target) return false;
    const tagName = target.tagName;
    return tagName === 'INPUT' || tagName === 'TEXTAREA' ||
        tagName === 'SELECT' || target.isContentEditable === true;
  }

  // An element absorbs the key only if it both overflows on the axis being
  // scrolled and is configured to scroll on that axis. The cheap dimension
  // test runs first because getComputedStyle forces a style recalc, and this
  // runs on every keypress. Each axis is read from its own longhand: the
  // 'overflow' shorthand serializes as two values when the axes differ, which
  // is the common 'overflow-x: hidden; overflow-y: auto' pane.
  function canScroll(node, horizontal) {
    const overflows = horizontal ? node.scrollWidth > node.clientWidth
                                 : node.scrollHeight > node.clientHeight;
    if (!overflows) return false;
    const style = window.getComputedStyle(node);
    const overflow = horizontal ? style.overflowX : style.overflowY;
    return overflow === 'auto' || overflow === 'scroll';
  }

  // Walks up from the event target so nested scrollers keep their behavior.
  // <body> is included because pages that pin the root height make it the
  // scroll container.
  function hasScrollableAncestor(target, horizontal) {
    let node = target;
    while (node && node !== document.documentElement) {
      if (canScroll(node, horizontal)) return true;
      node = node.parentElement;
    }
    return false;
  }

  function rootCanScroll(horizontal) {
    const scroller = document.scrollingElement || document.documentElement;
    if (!scroller) return false;
    // Tolerate a pixel of rounding so subpixel layouts do not look scrollable.
    return horizontal ? scroller.scrollWidth > window.innerWidth + 1
                      : scroller.scrollHeight > window.innerHeight + 1;
  }

  window.addEventListener('keydown', function(event) {
    if (!SCROLL_KEYS.has(event.key)) return;
    if (event.defaultPrevented) return;
    // Alt and Meta turn arrows into browser history navigation, and Ctrl is
    // reserved for shortcuts, so none of them are scroll intent.
    if (event.altKey || event.metaKey || event.ctrlKey) return;

    const target = event.target;
    if (isTextEntryTarget(target)) return;

    // Anything that can still absorb the scroll gets to keep it.
    const horizontal = HORIZONTAL_KEYS.has(event.key);
    if (rootCanScroll(horizontal)) return;
    if (hasScrollableAncestor(target, horizontal)) return;

    event.preventDefault();
  }, {capture: true, passive: false});
})();</script><script data-bard-client-injected="true">(function() {
  // Ensure this script is executed only once
  if (window.firebaseAuthBridgeScriptLoaded) {
    return;
  }
  window.firebaseAuthBridgeScriptLoaded = true;

  let nextTokenPromiseId = 0;

  // Stores { resolve, reject } for ongoing token requests
  const pendingTokenPromises = {};

  // Listen for messages from the Host Application
  window.addEventListener('message', function(event) {

    const messageData = event.data;

  if (messageData && messageData.type === 'RESOLVE_NEW_FIREBASE_TOKEN') {
      const { success, token, error, promiseId } = messageData ?? {};
      if (pendingTokenPromises[promiseId]) {
        if (success) {
          pendingTokenPromises[promiseId].resolve(token);
        } else {
          pendingTokenPromises[promiseId].reject(new Error(error || 'Token refresh failed from host.'));
        }
        delete pendingTokenPromises[promiseId];
      }
    }
  });

  // Expose a function for the Generated App to request a new Firebase token
  window.requestNewFirebaseToken = function() {
    const currentPromiseId = nextTokenPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingTokenPromises[currentPromiseId] = { resolve, reject };
    });
    if (window.parent && window.parent !== window) {
      window.parent.postMessage({
        type: 'REQUEST_NEW_FIREBASE_TOKEN',
        promiseId: currentPromiseId
      }, '*');
    } else {
      pendingTokenPromises[currentPromiseId].reject(new Error('No parent window to request token from.'));
      delete pendingTokenPromises[currentPromiseId];
    }
    return promise;
  };
})();</script><script data-bard-client-injected="true">
let realOriginalGetUserMedia = null;
if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
  realOriginalGetUserMedia = navigator.mediaDevices.getUserMedia.bind(navigator.mediaDevices);
}

(function() {
  if (navigator.mediaDevices && navigator.mediaDevices.__proto__) {
    try {
      Object.defineProperty(navigator.mediaDevices.__proto__, 'getUserMedia', {
        get: function() {
          return undefined; // Or throw an error
        },
        configurable: false
      });
    } catch (error) {
      console.error("Error defining prototype getter:", error);
    }
  }
})();

(function() {
  const pendingMediaResolvers = {};
  let nextMediaPromiseId = 0;

  function requestMediaPermissions(constraints) {
    const mediaPromiseId = nextMediaPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingMediaResolvers[mediaPromiseId] = (granted) => {
        delete pendingMediaResolvers[mediaPromiseId];
        resolve(granted);
      };
    });

    window.parent.postMessage({
      type: 'requestMediaPermission',
      constraints: constraints,
      promiseId: mediaPromiseId,
    }, '*');

    return promise;
  }

  let originalGetUserMedia = realOriginalGetUserMedia;

  function interceptGetUserMedia() {
    if (navigator.mediaDevices) {
      Object.defineProperty(navigator.mediaDevices, 'getUserMedia', {
        value: function(constraints) {
          return requestMediaPermissions(constraints).then((granted) => {
            if (granted) {
              if (originalGetUserMedia) {
                return originalGetUserMedia(constraints);
              } else {
                throw new Error("Original getUserMedia not available.");
              }
            } else {
              throw new DOMException('Permission denied', 'NotAllowedError');
            }
          });
        },
        writable: false,
        configurable: false
      });
    }
  }

  interceptGetUserMedia();

  const observer = new MutationObserver(function(mutationsList, observer) {
    for (const mutation of mutationsList) {
      if (mutation.type === 'reconfigured' && mutation.name === 'getUserMedia' && mutation.object === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'attributes' && mutation.attributeName === 'getUserMedia' && mutation.target === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'childList' && mutation.addedNodes) {
        mutation.addedNodes.forEach(node => {
          if (node === navigator.mediaDevices) {
            interceptGetUserMedia();
          }
        });
      }
    }
  });

  function interceptSpeechRecognition() {
    if (!window.SpeechRecognition && !window.webkitSpeechRecognition) {
      return;
    }

    const OriginalSpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

    const SpeechRecognitionWrapper = function(...args) {
      const recognizer = new OriginalSpeechRecognition(...args);
      const originalStart = recognizer.start.bind(recognizer);

      recognizer.start = function() {
        requestMediaPermissions({ audio: true }).then(granted => {
          if (granted) {
            originalStart();
          } else {
            const errorEvent = new SpeechRecognitionErrorEvent('error');
            errorEvent.error = 'not-allowed'; // This is the standard error for permission denial.
            recognizer.dispatchEvent(errorEvent);
          }
        });
      };

      return recognizer;
    };

    SpeechRecognitionWrapper.prototype = OriginalSpeechRecognition.prototype;
    SpeechRecognitionWrapper.prototype.constructor = SpeechRecognitionWrapper;

    if (window.SpeechRecognition) {
      window.SpeechRecognition = SpeechRecognitionWrapper;
    }
    if (window.webkitSpeechRecognition) {
      window.webkitSpeechRecognition = SpeechRecognitionWrapper;
    }
  }

  interceptSpeechRecognition();

  window.addEventListener('message', function(event) {
    if (event.data) {
      if (event.data.type === 'resolveMediaPermission') {
        const { promiseId, granted } = event.data;
        if (pendingMediaResolvers[promiseId]) {
          pendingMediaResolvers[promiseId](granted);
        }
      }
    }
  });

})();</script><script ws-interception-config="{&quot;parentOrigin&quot;:&quot;https://gemini.google.com&quot;,&quot;proxiedDomains&quot;:[]}" data-bard-client-injected="true">(function(){'use strict';var u=typeof Object.defineProperties=="function"?Object.defineProperty:function(b,d,e){if(b==Array.prototype||b==Object.prototype)return b;b[d]=e.value;return b};function v(b){b=["object"==typeof globalThis&&globalThis,b,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var d=0;d<b.length;++d){var e=b[d];if(e&&e.Math==Math)return e}throw Error("Cannot find global object");}var w=v(this);
function y(b,d){if(d)a:{var e=w;b=b.split(".");for(var h=0;h<b.length-1;h++){var k=b[h];if(!(k in e))break a;e=e[k]}b=b[b.length-1];h=e[b];d=d(h);d!=h&&d!=null&&u(e,b,{configurable:!0,writable:!0,value:d})}}function z(b){function d(h){return b.next(h)}function e(h){return b.throw(h)}return new Promise(function(h,k){function m(n){n.done?h(n.value):Promise.resolve(n.value).then(d,e).then(m,k)}m(b.next())})}y("globalThis",function(b){return b||w});/*

 Copyright The Closure Library Authors.
 SPDX-License-Identifier: Apache-2.0
*/
function A(b,d){function e(){}e.prototype=d.prototype;b.i=d.prototype;b.prototype=new e;b.prototype.constructor=b;b.h=function(h,k,m){for(var n=Array(arguments.length-2),p=2;p<arguments.length;p++)n[p-2]=arguments[p];return d.prototype[k].apply(h,n)}};function B(b,d,e="*"){function h(a){if(typeof a==="string")return F.encode(a).buffer;if(a instanceof ArrayBuffer)return a.slice(0);if(ArrayBuffer.isView(a))return a.buffer.slice(a.byteOffset,a.byteOffset+a.byteLength);throw Error("Invalid data type");}function k(a){a=h(a);var f={type:"send",data:new Uint8Array(a)},g;(g=r)==null||g.postMessage(f,[a])}function m(){if(!r)throw Error("Data port not captured yet.");r.onmessage=a=>{if(a.data.type==="message"){a=new MessageEvent("message",{data:G.decode(a.data.data)});
let f;(f=c.onmessage)==null||f.call(c,a);c.dispatchEvent(a)}}}function n(){if(!t)throw Error("Control port not captured yet.");t.onmessage=a=>{switch(a.data.type){case "open":l=1;var f=new Event("open"),g;(g=c.onopen)==null||g.call(c,f);c.dispatchEvent(f);q.forEach(H=>{k(H)});q=[];break;case "close":g=a.data;l=3;g=new CloseEvent("close",{code:g.code,reason:g.reason,wasClean:g.wasClean});(f=c.onclose)==null||f.call(c,g);c.dispatchEvent(g);break;case "error":l=3;f=new Event("error");let x;(x=c.onerror)==
null||x.call(c,f);c.dispatchEvent(f)}}}function p(a){return z(function*(){var f=new MessageChannel;t=f.port1;var g=new MessageChannel;r=g.port1;n();m();window.parent.postMessage({type:"websocket_open",portOrdering:["control","data"],url:b,protocols:a||[],connectionId:I},e,[f.port2,g.port2])}())}var c=Reflect.construct(EventTarget,[],new.target);c.CONNECTING=0;c.OPEN=1;c.CLOSING=2;c.CLOSED=3;c.url=b;c.binaryType="arraybuffer";c.protocol="";c.extensions="";var l=0,t=null,r=null,q=[],F=new TextEncoder,
G=new TextDecoder;c.onopen=null;c.onmessage=null;c.onclose=null;c.onerror=null;Object.defineProperty(c,"readyState",{get:()=>l,enumerable:!0,configurable:!0});Object.defineProperty(c,"bufferedAmount",{get:()=>{var a=0;q.forEach(f=>{a+=typeof f==="string"?f.length:f.byteLength});return a},enumerable:!0,configurable:!0});var I=function(){var a;return((a=globalThis.crypto)==null?0:a.randomUUID)?globalThis.crypto.randomUUID():"xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g,f=>{var g=Math.random()*
16|0;return(f==="x"?g:g&3|8).toString(16)})}();c.send=a=>{if(l===1)a instanceof Blob?a.arrayBuffer().then(f=>{k(f)}):k(a);else if(l===0)if(typeof a==="string")q.push(a);else if(a instanceof ArrayBuffer||ArrayBuffer.isView(a))q.push(h(a));else throw Error("Sending Blob is not supported before the connection is open.");else console.debug("WebSocket send called in CLOSING or CLOSED state; ignored.")};c.close=(a=1E3,f="")=>{if(l!==2&&l!==3){l=2;a={type:"close",code:a,reason:f,wasClean:a===1E3};var g;
(g=t)==null||g.postMessage(a)}};Promise.resolve().then(()=>p(d));return c}A(B,EventTarget);var C=document.currentScript,D=C==null?void 0:C.getAttribute("ws-interception-config");if(!D)throw Error("WebSocket Interceptor: Missing ws-interception-config attribute in the script tag.");var E=JSON.parse(D);if(!E.parentOrigin||typeof E.parentOrigin!=="string")throw Error("WebSocket Interceptor: Invalid parentOrigin in ws-interception-config");
(function(b){var d=Object.getOwnPropertyDescriptor(window,"WebSocket");if(!d||d.writable||d.configurable)d=Object.assign(function(e,h){try{let k=(new URL(e)).hostname;if(b.proxiedDomains.some(m=>k===m||k.endsWith(`.${m}`)))return new B(e,h,b.parentOrigin)}catch(k){throw window.parent.postMessage({type:"websocket_blocked",url:e,reason:"blocked_invalid_url"},b.parentOrigin),new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");}window.parent.postMessage({type:"websocket_blocked",
url:e,reason:"blocked_domain_not_allowlisted"},b.parentOrigin);throw new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");},{CONNECTING:0,OPEN:1,CLOSING:2,CLOSED:3}),Object.defineProperty(window,"WebSocket",{value:d,writable:!1,configurable:!1})})({proxiedDomains:E.proxiedDomains||[],parentOrigin:E.parentOrigin});}).call(this);
</script><script data-bard-client-injected="true">((function(modelInformation) {
  const originalFetch = window.fetch;
  // TODO: b/421908508 - Move these out of the script and match all generative AI model calls.
  let googleLlmBaseApiUrls = [
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':streamGenerateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageEditModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageTransformModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.ttsModelName + ':generateContent',
  ];
  modelInformation.deprecatedTextModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
    );
  });
  modelInformation.deprecatedImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predict',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predictLongRunning',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedGenerateImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedImageTransformModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });

  const pendingFetchResolvers = {};
  let nextPromiseId = 0;

  function handleStringInput(input, optionsArgument) {
    const actualUrl = input;
    const fetchCallArgs = [actualUrl, optionsArgument];
    const effectiveOptions = optionsArgument || {};
    const bodyForApiKeyCheck = effectiveOptions.body;
    const bodyForPostMessage = effectiveOptions.body;
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  function handleRequestInput(input, optionsArgument) {
    const actualUrl = input.url;
    const fetchCallArgs = [input, optionsArgument];
    const effectiveOptions = { method: input.method, headers: new Headers(input.headers) };
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (optionsArgument) {
      if (optionsArgument.method) effectiveOptions.method = optionsArgument.method;
      if (optionsArgument.headers) effectiveOptions.headers = new Headers(optionsArgument.headers);
      if ('body' in optionsArgument) {
        bodyForApiKeyCheck = optionsArgument.body;
        bodyForPostMessage = optionsArgument.body;
      } else {
        bodyForApiKeyCheck = undefined;
        bodyForPostMessage = input.body;
      }
    } else {
      bodyForApiKeyCheck = undefined;
      bodyForPostMessage = input.body;
    }
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  window.fetch = function(input, optionsArgument) {
    let actualUrl;
    let fetchCallArgs;
    let effectiveOptions = {};
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (typeof input === 'string') {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleStringInput(input, optionsArgument));
    } else if (input instanceof Request) {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleRequestInput(input, optionsArgument));
    } else {
      return originalFetch.apply(window, [input, optionsArgument]);
    }

    effectiveOptions.method = effectiveOptions.method || 'GET';
    if (!effectiveOptions.headers) {
      effectiveOptions.headers = new Headers();
    }


    if (typeof actualUrl === 'string' && googleLlmBaseApiUrls.some((url) => actualUrl.startsWith(url))) {
      let apiKeyIsNull = true;

      const regex = new RegExp("models/([^:]+)");
      const modelNameMatch = actualUrl.match(regex);
      const modelName = modelNameMatch ? modelNameMatch[1] : 'unspecified';


      try {
        const urlObject = new URL(actualUrl);  // Use URL object for robust parsing
        const apiKeyParam = urlObject.searchParams.get('key');
        if (apiKeyParam) {
          apiKeyIsNull = false;
        }
      } catch (e) {
        // Continue checks even if URL parsing fails
      }

      if (apiKeyIsNull && effectiveOptions.headers) {
        const h = new Headers(effectiveOptions.headers);
        const apiKeyHeaderValue = h.get('X-API-Key') || h.get('x-api-key');
        if (apiKeyHeaderValue) {
          apiKeyIsNull = false;
          return originalFetch.apply(window, fetchCallArgs);
        }
      }

      if (apiKeyIsNull && effectiveOptions.method && ['POST', 'PUT', 'PATCH'].includes(effectiveOptions.method.toUpperCase()) && typeof bodyForApiKeyCheck === 'string') {
        try {
          const bodyData = JSON.parse(bodyForApiKeyCheck);
          if (bodyData && bodyData.apiKey) {
            apiKeyIsNull = false;
            return originalFetch.apply(window, fetchCallArgs);
          }
        } catch (e) {
          // Ignore JSON parsing errors
        }
      }

      if(apiKeyIsNull) {
        const promiseId = nextPromiseId++;
        const promise = new Promise((resolve) => {
          pendingFetchResolvers[promiseId] = (resolvedResponse) => {
            delete pendingFetchResolvers[promiseId];
            resolve(resolvedResponse);
          };
        });

        let serializedBodyForPostMessage;
        if (typeof bodyForPostMessage === 'string' || bodyForPostMessage == null) {
            serializedBodyForPostMessage = bodyForPostMessage;
        } else if (bodyForPostMessage instanceof ReadableStream) {
            serializedBodyForPostMessage = null;
        } else {
            try {
                serializedBodyForPostMessage = JSON.stringify(bodyForPostMessage);
            } catch (e) {
                serializedBodyForPostMessage = null;
            }
        }

        const messageOptions = {
            method: effectiveOptions.method,
            headers: Object.fromEntries(new Headers(effectiveOptions.headers).entries()),
            body: serializedBodyForPostMessage
        };

        window.parent.postMessage({
          type: 'requestFetch',
          url: actualUrl,
          modelName: modelName,
          options: messageOptions,
          promiseId: promiseId,
        }, '*');

        return promise;
      }
      return originalFetch.apply(window, fetchCallArgs);
    }
    return originalFetch.apply(window, fetchCallArgs);
  };

  window.addEventListener('message', function(event) {
    if (event.data && event.data.type === 'resolveFetch') {
      const { promiseId, response } = event.data;
      if (pendingFetchResolvers[promiseId]) {
        try {
          const reconstructedResponse = new Response(response.body, {
            status: response.status,
            statusText: response.statusText,
            headers: new Headers(response.headers),
          });
          pendingFetchResolvers[promiseId](reconstructedResponse);
        } catch (error) {
          pendingFetchResolvers[promiseId](new Response(null, { status: 500, statusText: "Interceptor Response Reconstruction Error" }));
        }
      }
    }
  });

}))({"textModelName":"gemini-3-flash-preview","imageModelName":"imagen-4.0-generate-001","imageEditModelName":"gemini-3.1-flash-image","imageTransformModelName":"gemini-3-pro-image","videoModelName":"veo-2.0-generate-001","ttsModelName":"gemini-2.5-flash-preview-tts","deprecatedTextModelNames":["gemini-2.0-flash","gemini-2.5-flash","gemini-2.5-flash-preview-04-17","gemini-2.5-flash-preview-05-20","gemini-2.5-flash-preview-09-2025"],"deprecatedImageModelNames":["imagen-3.0-generate-001","imagen-3.0-generate-002"],"deprecatedGenerateImageModelNames":["gemini-2.5-flash-image-preview","gemini-2.5-flash-image","gemini-3.1-flash-image-preview"],"deprecatedImageTransformModelNames":["gemini-3-pro-image-preview-11-2025"]})</script><script data-bard-client-injected="true">(function() {
  const OVERLAY_SELECTOR =
    'dialog[open], [role="dialog"], [role="alertdialog"], [role="menu"], [role="listbox"], [role="combobox"]';

  function isVisibleOverlay(element) {
    if (element.closest('[hidden], [aria-hidden="true"], [inert]')) {
      return false;
    }
    if (window.getComputedStyle(element).visibility === 'hidden') {
      return false;
    }
    for (let cur = element; cur; cur = cur.parentElement) {
      if (window.getComputedStyle(cur).display === 'none') {
        return false;
      }
    }
    return true;
  }

  function hasOpenOverlay() {
    const candidates = document.querySelectorAll(OVERLAY_SELECTOR);
    for (let i = 0; i < candidates.length; i++) {
      if (isVisibleOverlay(candidates[i])) {
        return true;
      }
    }
    try {
      if (document.querySelector('[popover]:popover-open')) {
        return true;
      }
    } catch (e) {
      // Ignore engines that do not support :popover-open.
    }
    return false;
  }

  function isNonEmptySearchInput(target) {
    return (
      Boolean(target) &&
      target.tagName === 'INPUT' &&
      typeof target.type === 'string' &&
      target.type.toLowerCase() === 'search' &&
      typeof target.value === 'string' &&
      target.value.length > 0
    );
  }

  function shouldIgnoreEscape(event) {
    return (
      event.key !== 'Escape' ||
      event.altKey ||
      event.ctrlKey ||
      event.metaKey ||
      event.shiftKey ||
      event.isComposing ||
      event.repeat ||
      event.keyCode === 229 ||
      isNonEmptySearchInput(event.target)
    );
  }

  let shouldIgnoreCaptureState = false;

  window.addEventListener(
    'keydown',
    function(event) {
      if (event.key === 'Escape') {
        shouldIgnoreCaptureState =
          hasOpenOverlay() || isNonEmptySearchInput(event.target);
      }
    },
    {capture: true},
  );

  window.addEventListener('keydown', function(event) {
    if (
      shouldIgnoreEscape(event) ||
      event.defaultPrevented ||
      shouldIgnoreCaptureState
    ) {
      return;
    }
    const wasBlockedOnCapture = shouldIgnoreCaptureState;
    queueMicrotask(function() {
      if (event.defaultPrevented || wasBlockedOnCapture) {
        return;
      }
      if (window.parent && window.parent !== window) {
        window.parent.postMessage({'type': 'escapeKey'}, '*');
      }
    });
  });
})();</script><script data-bard-client-injected="true">(function() {
  function normalizeSlug(str) {
    try {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^p{L}p{N}s_-]/gu, '')
        .replace(/s+/g, '-');
    } catch (e) {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9s_-]/g, '')
        .replace(/s+/g, '-');
    }
  }

  function findTargetElement(hash) {
    if (!hash || hash === '#') {
      return null;
    }
    const rawId = hash.startsWith('#') ? hash.slice(1) : hash;
    let decodedId = rawId;
    try {
      decodedId = decodeURIComponent(rawId);
    } catch (e) {
      // Ignore URI malformed errors.
    }

    // 1. Direct ID match (raw and decoded).
    let target = document.getElementById(rawId) || document.getElementById(decodedId);
    if (target) {
      return target;
    }

    // 2. Name attribute match (<a name="...">).
    try {
      if (typeof CSS !== 'undefined' && CSS.escape) {
        target =
          document.querySelector('[name="' + CSS.escape(rawId) + '"]') ||
          document.querySelector('[name="' + CSS.escape(decodedId) + '"]');
      } else {
        const namedElements = document.getElementsByName(rawId);
        if (namedElements && namedElements.length > 0) {
          return namedElements[0];
        }
      }
    } catch (e) {
      // Ignore querySelector syntax errors.
    }
    if (target) {
      return target;
    }

    // 3. Match heading text by slug (for Markdown TOCs where headings lack explicit IDs).
    const targetSlug = normalizeSlug(decodedId);
    if (targetSlug) {
      for (const heading of document.querySelectorAll('h1, h2, h3, h4, h5, h6')) {
        if (normalizeSlug(heading.textContent || '') === targetSlug) {
          return heading;
        }
      }
    }

    return null;
  }

  document.addEventListener('click', function(event) {
    const target = event.target;
    const anchor = target && typeof target.closest === 'function' ? target.closest('a') : null;
    if (!anchor) {
      return;
    }

    const href = anchor.getAttribute('href');
    if (
      !href ||
      href.trim().toLowerCase().startsWith('javascript:') ||
      anchor.hasAttribute('download')
    ) {
      return;
    }

    // Check if the link is an in-page hash / anchor link.
    if (href.startsWith('#')) {
      event.preventDefault();
      const targetElement = findTargetElement(href);
      if (targetElement) {
        targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
      }
      return;
    }

    // Check if the URL has the same origin/pathname but with a hash.
    try {
      const url = new URL(anchor.href, window.location.href);
      if (
        url.hash &&
        url.origin === window.location.origin &&
        url.pathname === window.location.pathname
      ) {
        event.preventDefault();
        const targetElement = findTargetElement(url.hash);
        if (targetElement) {
          targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
        }
        return;
      }
    } catch (e) {
      // Fall through if URL parsing fails.
    }

    // For all external or full navigation links, prevent iframe-level navigation
    // (which breaks in AGSA WebView or sandboxed iframes) and ensure they open
    // safely in a new tab/window.
    if (anchor.target !== '_blank') {
      event.preventDefault();
      window.open(anchor.href, '_blank', 'noopener,noreferrer');
    }
  }, {capture: true});
})();</script><script data-bard-client-injected="true">(function(){'use strict';function a(){window.parent.postMessage({type:"interaction"},"*")}window.addEventListener("click",a,{capture:!0,passive:!0});window.addEventListener("touchstart",a,{capture:!0,passive:!0});window.addEventListener("keydown",a,{capture:!0,passive:!0});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const originalConsoleLog = console.log;
  const originalConsoleError = console.error;

    /**
   * Normalizes an error event or a promise rejection reason into a structured error object.
   * @param {*} errorEventOrReason The error object or reason.
   * @return {object} Structured error data { message, name, stack }.
   */
  function getErrorObject(errorEventOrReason) {
    if (errorEventOrReason instanceof Error) {
      return {
        message: errorEventOrReason.message,
        name: errorEventOrReason.name,
        stack: errorEventOrReason.stack,
      };
    }
    // Fallback for non-Error objects.
    try {
      return {
        message: JSON.stringify(errorEventOrReason),
        name: 'UnknownErrorType',
        stack: null,
      };
    } catch (e) {
      return {
        message: String(errorEventOrReason),
        name: 'UnknownErrorTypeNonStringifiable',
        stack: null,
      };
    }
  }

  /**
   * Converts an array of arguments (from log/error) into a single string.
   * Handles Error objects specially to include their message and stack.
   * @param {Array<*>} args - Arguments passed to console methods.
   * @return {string} A string representation of the arguments.
   */
  function stringifyArgs(args) {
    return args
      .map((arg) => {
        if (arg instanceof Error) {
          const {message, stack} = arg;
          return `Error: ${message}${stack ? ('\nStack: ' + stack) : ''}`;
        }
        if (typeof arg === 'object' && arg !== null) {
          try {
            return JSON.stringify(arg);
          } catch (error) {
            return '[Circular Object]';
          }
        } else {
          return String(arg);
        }
      })
      .join(' ');
  }

  console.log = function(...args) {
    const logString = stringifyArgs(args);
    window.parent.postMessage({ type: 'log', message: logString }, '*');
    originalConsoleLog.apply(console, args);
  };

  console.error = function(...args) {
    let errorData;
    if (args.length > 0 && args[0] instanceof Error) {
      const err = args[0];
      // If the first arg is an Error, capture its details.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        ...getErrorObject(err),
        rawArgsString: stringifyArgs(args.slice(1)),
        timestamp: new Date().toISOString(),
      };
    } else {
      // If not an Error object, treat all args as a general error message.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        message: stringifyArgs(args),
        name: 'ConsoleLoggedError',
        stack: null,
        timestamp: new Date().toISOString(),
      };
    }
    window.parent.postMessage(errorData, '*');
    originalConsoleError.apply(console, args);
  };

  // Listen for global unhandled synchronous errors.
  window.addEventListener('error', function(event) {
    const errorDetails = event.error ? getErrorObject(event.error) : {
      message: event.message,
      name: 'GlobalError',
      stack: null,
      filename: event.filename,
      lineno: event.lineno,
      colno: event.colno,
    };

    window.parent.postMessage({
      type: 'error',
      source: 'global',
      ...errorDetails,
      message: errorDetails.message || event.message,
      timestamp: new Date().toISOString(),
    }, '*');
  });

  // Listen for unhandled promise rejections (asynchronous errors).
  window.addEventListener('unhandledrejection', function(event) {
    const errorDetails = getErrorObject(event.reason);

    window.parent.postMessage({
      type: 'error',
      source: 'unhandledrejection',
      ...errorDetails,
      message: errorDetails.message || 'Unhandled Promise Rejection',
      timestamp: new Date().toISOString(),
    }, '*');
  });

})();</script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Liga del Estudio - Registro Semanal de Primaria</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&amp;family=Inter:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.2/dist/confetti.browser.min.js" crossorigin="anonymous"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Fredoka', 'sans-serif'],
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #f1f5f9;
      background-image: radial-gradient(#cbd5e1 1px, transparent 1px);
      background-size: 22px 22px;
    }
    .cell-btn {
      transition: transform 0.1s cubic-bezier(0.34, 1.56, 0.64, 1), background-color 0.15s ease, border-color 0.15s ease;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }
    .cell-btn:active {
      transform: scale(0.9);
    }
    @keyframes popIn {
      0% { transform: scale(0.94); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
    .animate-pop {
      animation: popIn 0.2s ease-out forwards;
    }
    .table-scroll::-webkit-scrollbar {
      height: 8px;
    }
    .table-scroll::-webkit-scrollbar-track {
      background: #e2e8f0;
      border-radius: 999px;
    }
    .table-scroll::-webkit-scrollbar-thumb {
      background: #94a3b8;
      border-radius: 999px;
    }
    @media print {
      .no-print {
        display: none !important;
      }
      body {
        background: #ffffff !important;
      }
      .shadow-sm, .shadow-md, .shadow-lg {
        box-shadow: none !important;
      }
    }
  </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:Inter, sans-serif;font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.pointer-events-auto{pointer-events:auto}.fixed{position:fixed}.sticky{position:sticky}.inset-0{inset:0px}.bottom-5{bottom:1.25rem}.left-0{left:0px}.right-5{right:1.25rem}.top-0{top:0px}.z-20{z-index:20}.z-30{z-index:30}.z-50{z-index:50}.z-10{z-index:10}.order-1{order:1}.order-2{order:2}.order-3{order:3}.mx-auto{margin-left:auto;margin-right:auto}.mb-1\.5{margin-bottom:0.375rem}.mb-6{margin-bottom:1.5rem}.mr-1{margin-right:0.25rem}.mt-1\.5{margin-top:0.375rem}.mt-6{margin-top:1.5rem}.inline-block{display:inline-block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-11{height:2.75rem}.h-3{height:0.75rem}.h-7{height:1.75rem}.h-9{height:2.25rem}.h-full{height:100%}.min-h-screen{min-height:100vh}.w-11{width:2.75rem}.w-12{width:3rem}.w-20{width:5rem}.w-28{width:7rem}.w-32{width:8rem}.w-40{width:10rem}.w-44{width:11rem}.w-48{width:12rem}.w-full{width:100%}.w-10{width:2.5rem}.w-5{width:1.25rem}.w-7{width:1.75rem}.min-w-\[1280px\]{min-width:1280px}.min-w-\[160px\]{min-width:160px}.min-w-\[170px\]{min-width:170px}.min-w-\[180px\]{min-width:180px}.min-w-\[200px\]{min-width:200px}.min-w-0{min-width:0px}.min-w-\[3\.4rem\]{min-width:3.4rem}.max-w-4xl{max-width:56rem}.max-w-\[1440px\]{max-width:1440px}.max-w-md{max-width:28rem}.max-w-sm{max-width:24rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.border-collapse{border-collapse:collapse}.cursor-pointer{cursor:pointer}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-start{align-items:flex-start}.items-end{align-items:flex-end}.items-center{align-items:center}.justify-end{justify-content:flex-end}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.gap-3\.5{gap:0.875rem}.gap-4{gap:1rem}.gap-1{gap:0.25rem}.space-y-3 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.75rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.75rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.divide-y > :not([hidden]) ~ :not([hidden]){--tw-divide-y-reverse:0;border-top-width:calc(1px * calc(1 - var(--tw-divide-y-reverse)));border-bottom-width:calc(1px * var(--tw-divide-y-reverse))}.divide-slate-100 > :not([hidden]) ~ :not([hidden]){--tw-divide-opacity:1;border-color:rgb(241 245 249 / var(--tw-divide-opacity, 1))}.divide-slate-200 > :not([hidden]) ~ :not([hidden]){--tw-divide-opacity:1;border-color:rgb(226 232 240 / var(--tw-divide-opacity, 1))}.overflow-hidden{overflow:hidden}.overflow-x-auto{overflow-x:auto}.truncate{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-xl{border-radius:0.75rem}.border{border-width:1px}.border-b{border-bottom-width:1px}.border-l{border-left-width:1px}.border-l-2{border-left-width:2px}.border-r{border-right-width:1px}.border-t{border-top-width:1px}.border-amber-200{--tw-border-opacity:1;border-color:rgb(253 230 138 / var(--tw-border-opacity, 1))}.border-amber-300{--tw-border-opacity:1;border-color:rgb(252 211 77 / var(--tw-border-opacity, 1))}.border-amber-400\/30{border-color:rgb(251 191 36 / 0.3)}.border-emerald-200{--tw-border-opacity:1;border-color:rgb(167 243 208 / var(--tw-border-opacity, 1))}.border-emerald-300{--tw-border-opacity:1;border-color:rgb(110 231 183 / var(--tw-border-opacity, 1))}.border-indigo-200{--tw-border-opacity:1;border-color:rgb(199 210 254 / var(--tw-border-opacity, 1))}.border-purple-200{--tw-border-opacity:1;border-color:rgb(233 213 255 / var(--tw-border-opacity, 1))}.border-purple-400\/30{border-color:rgb(192 132 252 / 0.3)}.border-sky-200{--tw-border-opacity:1;border-color:rgb(186 230 253 / var(--tw-border-opacity, 1))}.border-sky-300{--tw-border-opacity:1;border-color:rgb(125 211 252 / var(--tw-border-opacity, 1))}.border-slate-200{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.border-slate-200\/80{border-color:rgb(226 232 240 / 0.8)}.border-slate-300{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.border-slate-600{--tw-border-opacity:1;border-color:rgb(71 85 105 / var(--tw-border-opacity, 1))}.border-slate-600\/60{border-color:rgb(71 85 105 / 0.6)}.border-slate-700{--tw-border-opacity:1;border-color:rgb(51 65 85 / var(--tw-border-opacity, 1))}.border-amber-400{--tw-border-opacity:1;border-color:rgb(251 191 36 / var(--tw-border-opacity, 1))}.border-orange-300\/50{border-color:rgb(253 186 116 / 0.5)}.border-slate-200\/70{border-color:rgb(226 232 240 / 0.7)}.border-slate-300\/50{border-color:rgb(203 213 225 / 0.5)}.border-emerald-500{--tw-border-opacity:1;border-color:rgb(16 185 129 / var(--tw-border-opacity, 1))}.bg-amber-100{--tw-bg-opacity:1;background-color:rgb(254 243 199 / var(--tw-bg-opacity, 1))}.bg-amber-400\/20{background-color:rgb(251 191 36 / 0.2)}.bg-amber-50{--tw-bg-opacity:1;background-color:rgb(255 251 235 / var(--tw-bg-opacity, 1))}.bg-amber-950\/70{background-color:rgb(69 26 3 / 0.7)}.bg-blue-600{--tw-bg-opacity:1;background-color:rgb(37 99 235 / var(--tw-bg-opacity, 1))}.bg-emerald-100{--tw-bg-opacity:1;background-color:rgb(209 250 229 / var(--tw-bg-opacity, 1))}.bg-emerald-50{--tw-bg-opacity:1;background-color:rgb(236 253 245 / var(--tw-bg-opacity, 1))}.bg-indigo-50{--tw-bg-opacity:1;background-color:rgb(238 242 255 / var(--tw-bg-opacity, 1))}.bg-indigo-950{--tw-bg-opacity:1;background-color:rgb(30 27 75 / var(--tw-bg-opacity, 1))}.bg-orange-600{--tw-bg-opacity:1;background-color:rgb(234 88 12 / var(--tw-bg-opacity, 1))}.bg-purple-400\/20{background-color:rgb(192 132 252 / 0.2)}.bg-purple-50{--tw-bg-opacity:1;background-color:rgb(250 245 255 / var(--tw-bg-opacity, 1))}.bg-sky-100{--tw-bg-opacity:1;background-color:rgb(224 242 254 / var(--tw-bg-opacity, 1))}.bg-sky-50{--tw-bg-opacity:1;background-color:rgb(240 249 255 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-slate-100\/80{background-color:rgb(241 245 249 / 0.8)}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-slate-700{--tw-bg-opacity:1;background-color:rgb(51 65 85 / var(--tw-bg-opacity, 1))}.bg-slate-800{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.bg-slate-900\/55{background-color:rgb(15 23 42 / 0.55)}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-slate-200{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.bg-slate-400{--tw-bg-opacity:1;background-color:rgb(148 163 184 / var(--tw-bg-opacity, 1))}.bg-slate-50\/80{background-color:rgb(248 250 252 / 0.8)}.bg-white\/10{background-color:rgb(255 255 255 / 0.1)}.bg-emerald-600{--tw-bg-opacity:1;background-color:rgb(5 150 105 / var(--tw-bg-opacity, 1))}.bg-gradient-to-b{background-image:linear-gradient(to bottom, var(--tw-gradient-stops))}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.from-blue-600{--tw-gradient-from:#2563eb var(--tw-gradient-from-position);--tw-gradient-to:rgb(37 99 235 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-blue-950{--tw-gradient-from:#172554 var(--tw-gradient-from-position);--tw-gradient-to:rgb(23 37 84 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-purple-950{--tw-gradient-from:#3b0764 var(--tw-gradient-from-position);--tw-gradient-to:rgb(59 7 100 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.via-indigo-950{--tw-gradient-to:rgb(30 27 75 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #1e1b4b var(--tw-gradient-via-position), var(--tw-gradient-to)}.to-indigo-600{--tw-gradient-to:#4f46e5 var(--tw-gradient-to-position)}.to-slate-900{--tw-gradient-to:#0f172a var(--tw-gradient-to-position)}.p-1\.5{padding:0.375rem}.p-2{padding:0.5rem}.p-3\.5{padding:0.875rem}.p-4{padding:1rem}.p-6{padding:1.5rem}.px-1{padding-left:0.25rem;padding-right:0.25rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.px-6{padding-left:1.5rem;padding-right:1.5rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.py-4{padding-top:1rem;padding-bottom:1rem}.py-5{padding-top:1.25rem;padding-bottom:1.25rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.text-left{text-align:left}.text-center{text-align:center}.text-right{text-align:right}.font-display{font-family:Fredoka, sans-serif}.font-mono{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace}.font-sans{font-family:Inter, sans-serif}.text-2xl{font-size:1.5rem;line-height:2rem}.text-\[10px\]{font-size:10px}.text-\[11px\]{font-size:11px}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-base{font-size:1rem;line-height:1.5rem}.font-bold{font-weight:700}.font-extrabold{font-weight:800}.font-semibold{font-weight:600}.uppercase{text-transform:uppercase}.leading-relaxed{line-height:1.625}.tracking-tight{letter-spacing:-0.025em}.tracking-wider{letter-spacing:0.05em}.text-slate-800{--tw-text-opacity:1;color:rgb(30 41 59 / var(--tw-text-opacity, 1))}.text-amber-300{--tw-text-opacity:1;color:rgb(252 211 77 / var(--tw-text-opacity, 1))}.text-amber-500{--tw-text-opacity:1;color:rgb(245 158 11 / var(--tw-text-opacity, 1))}.text-amber-600{--tw-text-opacity:1;color:rgb(217 119 6 / var(--tw-text-opacity, 1))}.text-amber-700{--tw-text-opacity:1;color:rgb(180 83 9 / var(--tw-text-opacity, 1))}.text-amber-800{--tw-text-opacity:1;color:rgb(146 64 14 / var(--tw-text-opacity, 1))}.text-blue-600{--tw-text-opacity:1;color:rgb(37 99 235 / var(--tw-text-opacity, 1))}.text-emerald-300{--tw-text-opacity:1;color:rgb(110 231 183 / var(--tw-text-opacity, 1))}.text-emerald-600{--tw-text-opacity:1;color:rgb(5 150 105 / var(--tw-text-opacity, 1))}.text-emerald-700{--tw-text-opacity:1;color:rgb(4 120 87 / var(--tw-text-opacity, 1))}.text-emerald-800{--tw-text-opacity:1;color:rgb(6 95 70 / var(--tw-text-opacity, 1))}.text-indigo-300{--tw-text-opacity:1;color:rgb(165 180 252 / var(--tw-text-opacity, 1))}.text-indigo-600{--tw-text-opacity:1;color:rgb(79 70 229 / var(--tw-text-opacity, 1))}.text-indigo-700{--tw-text-opacity:1;color:rgb(67 56 202 / var(--tw-text-opacity, 1))}.text-indigo-800{--tw-text-opacity:1;color:rgb(55 48 163 / var(--tw-text-opacity, 1))}.text-purple-200{--tw-text-opacity:1;color:rgb(233 213 255 / var(--tw-text-opacity, 1))}.text-purple-600{--tw-text-opacity:1;color:rgb(147 51 234 / var(--tw-text-opacity, 1))}.text-purple-700{--tw-text-opacity:1;color:rgb(126 34 206 / var(--tw-text-opacity, 1))}.text-rose-600{--tw-text-opacity:1;color:rgb(225 29 72 / var(--tw-text-opacity, 1))}.text-sky-300{--tw-text-opacity:1;color:rgb(125 211 252 / var(--tw-text-opacity, 1))}.text-sky-700{--tw-text-opacity:1;color:rgb(3 105 161 / var(--tw-text-opacity, 1))}.text-sky-800{--tw-text-opacity:1;color:rgb(7 89 133 / var(--tw-text-opacity, 1))}.text-slate-200{--tw-text-opacity:1;color:rgb(226 232 240 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-600{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.text-slate-700{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.text-slate-900{--tw-text-opacity:1;color:rgb(15 23 42 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.antialiased{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.opacity-40{opacity:0.4}.opacity-50{opacity:0.5}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-md{--tw-shadow:0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 4px 6px -1px var(--tw-shadow-color), 0 2px 4px -2px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.outline-none{outline:2px solid transparent;outline-offset:2px}.ring-2{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.ring-amber-400\/50{--tw-ring-color:rgb(251 191 36 / 0.5)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-colors{transition-property:color, background-color, border-color, fill, stroke, -webkit-text-decoration-color;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, -webkit-text-decoration-color;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-300{transition-duration:300ms}.hover\:bg-blue-700:hover{--tw-bg-opacity:1;background-color:rgb(29 78 216 / var(--tw-bg-opacity, 1))}.hover\:bg-emerald-100:hover{--tw-bg-opacity:1;background-color:rgb(209 250 229 / var(--tw-bg-opacity, 1))}.hover\:bg-indigo-100:hover{--tw-bg-opacity:1;background-color:rgb(224 231 255 / var(--tw-bg-opacity, 1))}.hover\:bg-orange-700:hover{--tw-bg-opacity:1;background-color:rgb(194 65 12 / var(--tw-bg-opacity, 1))}.hover\:bg-rose-50:hover{--tw-bg-opacity:1;background-color:rgb(255 241 242 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-200\/70:hover{background-color:rgb(226 232 240 / 0.7)}.hover\:bg-slate-50:hover{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-900:hover{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.hover\:bg-white\/80:hover{background-color:rgb(255 255 255 / 0.8)}.hover\:bg-amber-50:hover{--tw-bg-opacity:1;background-color:rgb(255 251 235 / var(--tw-bg-opacity, 1))}.hover\:bg-blue-50\/40:hover{background-color:rgb(239 246 255 / 0.4)}.hover\:bg-purple-50\/40:hover{background-color:rgb(250 245 255 / 0.4)}.hover\:bg-rose-100:hover{--tw-bg-opacity:1;background-color:rgb(255 228 230 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-200:hover{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.hover\:text-rose-700:hover{--tw-text-opacity:1;color:rgb(190 18 60 / var(--tw-text-opacity, 1))}.hover\:text-emerald-700:hover{--tw-text-opacity:1;color:rgb(4 120 87 / var(--tw-text-opacity, 1))}.focus\:bg-white:focus{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.focus\:ring-2:focus{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.focus\:ring-blue-500:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(59 130 246 / var(--tw-ring-opacity, 1))}@media (min-width: 640px){.sm\:block{display:block}.sm\:w-48{width:12rem}.sm\:w-60{width:15rem}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:gap-2{gap:0.5rem}.sm\:gap-6{gap:1.5rem}.sm\:p-8{padding:2rem}.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}.sm\:text-2xl{font-size:1.5rem;line-height:2rem}.sm\:text-3xl{font-size:1.875rem;line-height:2.25rem}.sm\:text-base{font-size:1rem;line-height:1.5rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}}@media (min-width: 768px){.md\:order-1{order:1}.md\:order-2{order:2}.md\:order-3{order:3}.md\:inline{display:inline}.md\:min-h-\[145px\]{min-height:145px}.md\:min-h-\[160px\]{min-height:160px}.md\:min-h-\[200px\]{min-height:200px}.md\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}}@media (min-width: 1024px){.lg\:flex-row{flex-direction:row}.lg\:items-center{align-items:center}.lg\:justify-between{justify-content:space-between}}</style></head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

  <!-- CABECERA SUPERIOR -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
    <div class="max-w-[1440px] mx-auto px-3 sm:px-6 py-3 space-y-3">
      
      <!-- Fila 1: Título, Semana editable y Utilidades -->
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-blue-600 to-indigo-600 text-white flex items-center justify-center text-xl shadow-md shrink-0">
            <i class="fa-solid fa-rocket"></i>
          </div>
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <h1 class="font-display text-xl sm:text-2xl font-bold text-slate-900 tracking-tight">
                Liga del Estudio
              </h1>
              <input type="text" id="week-label-input" value="Semana 1 — Lunes a Viernes" title="Haz clic para cambiar el nombre de la semana" class="text-xs sm:text-sm font-semibold text-slate-600 bg-slate-100 hover:bg-slate-200/70 focus:bg-white focus:ring-2 focus:ring-blue-500 rounded-xl px-3 py-1 outline-none transition w-48 sm:w-60">
            </div>
            <p class="text-xs text-slate-500 hidden sm:block">
              1 toque = <span class="text-emerald-600 font-bold">+Positivo</span> · 2 toques = <span class="text-rose-600 font-bold">−Negativo</span> · 3 toques = <span class="font-semibold">Vacío</span> · Meta: <span class="text-indigo-600 font-bold">110 pts (4D · 3E · 5O)</span>
            </p>
          </div>
        </div>

        <!-- Utilidades de la Barra Superior -->
        <div class="no-print flex flex-wrap items-center gap-1.5 sm:gap-2">
          <button onclick="togglePrivacyMode()" id="btn-privacy" title="Alternar entre nombres completos o solo las 2 primeras letras para proyectar" class="px-3 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
            <i class="fa-solid fa-eye-slash text-indigo-600"></i>
            <span id="privacy-label">Nombres / Iniciales</span>
          </button>

          <button onclick="exportBackupJSON()" title="Descargar copia de seguridad (.json) con todos los puntos" class="px-3 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
            <i class="fa-solid fa-floppy-disk text-blue-600"></i>
            <span>Guardar copia</span>
          </button>

          <button onclick="triggerImportBackup()" title="Cargar archivo .json desde otro ordenador" class="px-3 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
            <i class="fa-solid fa-folder-open text-amber-500"></i>
            <span>Cargar copia</span>
          </button>
          <input type="file" id="backup-file-input" accept=".json" class="hidden" onchange="handleImportBackup(event)">

          <button onclick="downloadWebHTML()" title="Descargar este archivo HTML para abrirlo en Chrome sin internet" class="px-3 py-2 rounded-xl border border-emerald-200 bg-emerald-50 hover:bg-emerald-100 text-emerald-800 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
            <i class="fa-solid fa-download"></i>
            <span>Descargar Web</span>
          </button>

          <button onclick="copyFullCodeToClipboard()" title="Copiar todo el código HTML limpio para pegarlo directamente en GitHub" class="px-3 py-2 rounded-xl border border-indigo-200 bg-indigo-50 hover:bg-indigo-100 text-indigo-800 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
            <i class="fa-solid fa-copy"></i>
            <span>Copiar Código</span>
          </button>

          <button onclick="window.print()" title="Imprimir tabla o clasificación" class="px-3 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer">
            <i class="fa-solid fa-print text-slate-600"></i>
            <span class="hidden md:inline">Imprimir</span>
          </button>

          <button onclick="toggleSound()" id="btn-sound" title="Silenciar o activar sonidos" class="p-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold transition cursor-pointer">
            <i id="sound-icon" class="fa-solid fa-volume-high text-blue-600 text-sm"></i>
          </button>
        </div>
      </div>

      <!-- Fila 2: Tres Ventanas / Pestañas Principales -->
      <nav aria-label="Navegación principal" class="no-print grid grid-cols-1 sm:grid-cols-3 gap-2 bg-slate-100 p-1.5 rounded-2xl border border-slate-200/80">
        <button id="tab-btn-daily" onclick="switchTab('daily')" class="py-2.5 px-4 rounded-xl font-display font-bold text-sm sm:text-base transition flex items-center justify-center gap-2 bg-blue-600 text-white shadow-sm cursor-pointer">
          <i class="fa-solid fa-table-cells"></i>
          <span>📋 Registro Diario</span>
        </button>

        <button id="tab-btn-weekly" onclick="switchTab('weekly')" class="py-2.5 px-4 rounded-xl font-display font-bold text-sm sm:text-base transition flex items-center justify-center gap-2 text-slate-700 hover:bg-white/80 cursor-pointer">
          <i class="fa-solid fa-trophy text-amber-500"></i>
          <span>🏆 Clasificación Semana</span>
        </button>

        <button id="tab-btn-general" onclick="switchTab('general')" class="py-2.5 px-4 rounded-xl font-display font-bold text-sm sm:text-base transition flex items-center justify-center gap-2 text-slate-700 hover:bg-white/80 cursor-pointer">
          <i class="fa-solid fa-crown text-purple-600"></i>
          <span>👑 Clasificación General (Fija)</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- CONTENIDO PRINCIPAL -->
  <main class="max-w-[1440px] w-full mx-auto px-3 sm:px-6 py-5 flex-1">

    <!-- =================================================================== -->
    <!-- PESTAÑA 1: REGISTRO DIARIO (LUNES A VIERNES D / E / O)              -->
    <!-- =================================================================== -->
    <section id="view-daily" class="space-y-4">
      
      <!-- Leyenda táctil y botón añadir alumno -->
      <div class="no-print bg-white rounded-2xl border border-slate-200 p-3.5 shadow-2xs flex flex-wrap items-center justify-between gap-3">
        <div class="flex flex-wrap items-center gap-2 text-xs font-semibold">
          <span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-700 border border-emerald-200">
            <strong>D</strong> Deberes: +10 / −10
          </span>
          <span class="px-2.5 py-1 rounded-lg bg-sky-50 text-sky-700 border border-sky-200">
            <strong>E</strong> Estudio: +15 / −15
          </span>
          <span class="px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700 border border-indigo-200">
            <strong>O</strong> Orden: +5 / −5
          </span>
          <span class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 border border-amber-200">
            🔥 Racha: +20 (Máx. 170 p)
          </span>
          <span class="px-2.5 py-1 rounded-lg bg-purple-50 text-purple-700 border border-purple-200">
            🎯 Objetivo: 4D (40) + 3E (45) + 5O (25) = 110 p
          </span>
        </div>

        <div class="flex items-center gap-2">
          <input type="text" id="new-student-input" placeholder="Añadir alumno/a..." onkeypress="if(event.key === 'Enter') addStudent()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs sm:text-sm focus:ring-2 focus:ring-blue-500 outline-none w-40 sm:w-48">
          <button onclick="addStudent()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs sm:text-sm font-bold transition cursor-pointer">
            + Añadir
          </button>
        </div>
      </div>

      <!-- Tabla Lunes a Viernes -->
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto table-scroll">
          <table class="w-full border-collapse text-left min-w-[1280px]">
            <thead>
              <tr class="bg-slate-800 text-white text-xs uppercase tracking-wider">
                <th rowspan="2" class="py-3 px-4 sticky left-0 bg-slate-800 z-20 w-48 border-r border-slate-700">Alumno / Alumna</th>
                <th colspan="3" class="py-2 px-1 text-center border-l-2 border-slate-600 bg-slate-800">Lunes</th>
                <th colspan="3" class="py-2 px-1 text-center border-l-2 border-slate-600 bg-slate-800">Martes</th>
                <th colspan="3" class="py-2 px-1 text-center border-l-2 border-slate-600 bg-slate-800">Miércoles</th>
                <th colspan="3" class="py-2 px-1 text-center border-l-2 border-slate-600 bg-slate-800">Jueves</th>
                <th colspan="3" class="py-2 px-1 text-center border-l-2 border-slate-600 bg-slate-800">Viernes</th>
                <th rowspan="2" class="py-3 px-3 text-center border-l-2 border-slate-600 bg-amber-950/70 w-28">
                  Racha<br><span class="text-[10px] text-amber-300 font-semibold">(+20)</span>
                </th>
                <th rowspan="2" class="py-3 px-3 text-center border-l-2 border-slate-600 bg-indigo-950 w-44">
                  Total<br><span class="text-[10px] text-indigo-300 font-semibold">Semana</span>
                </th>
              </tr>
              <tr class="bg-slate-700 text-slate-200 text-[11px] font-extrabold uppercase tracking-wider border-t border-slate-600">
                <th class="py-1.5 px-1 text-center border-l-2 border-slate-600 text-emerald-300 w-12" title="Deberes (+10 / -10)">D</th>
                <th class="py-1.5 px-1 text-center border-l border-slate-600/60 text-sky-300 w-12" title="Estudio (+15 / -15)">E</th>
                <th class="py-1.5 px-1 text-center border-l border-slate-600/60 text-indigo-300 w-12" title="Orden (+5 / -5)">O</th>

                <th class="py-1.5 px-1 text-center border-l-2 border-slate-600 text-emerald-300 w-12" title="Deberes (+10 / -10)">D</th>
                <th class="py-1.5 px-1 text-center border-l border-slate-600/60 text-sky-300 w-12" title="Estudio (+15 / -15)">E</th>
                <th class="py-1.5 px-1 text-center border-l border-slate-600/60 text-indigo-300 w-12" title="Orden (+5 / -5)">O</th>

                <th class="py-1.5 px-1 text-center border-l-2 border-slate-600 text-emerald-300 w-12" title="Deberes (+10 / -10)">D</th>
                <th class="py-1.5 px-1 text-center border-l border-slate-600/60 text-sky-300 w-12" title="Estudio (+15 / -15)">E</th>
                <th class="py-1.5 px-1 text-center border-l border-slate-600/60 text-indigo-300 w-12" title="Orden (+5 / -5)">O</th>

                <th class="py-1.5 px-1 text-center border-l-2 border-slate-600 text-emerald-300 w-12" title="Deberes (+10 / -10)">D</th>
                <th class="py-1.5 px-1 text-center border-l border-slate-600/60 text-sky-300 w-12" title="Estudio (+15 / -15)">E</th>
                <th class="py-1.5 px-1 text-center border-l border-slate-600/60 text-indigo-300 w-12" title="Orden (+5 / -5)">O</th>

                <th class="py-1.5 px-1 text-center border-l-2 border-slate-600 text-emerald-300 w-12" title="Deberes (+10 / -10)">D</th>
                <th class="py-1.5 px-1 text-center border-l border-slate-600/60 text-sky-300 w-12" title="Estudio (+15 / -15)">E</th>
                <th class="py-1.5 px-1 text-center border-l border-slate-600/60 text-indigo-300 w-12" title="Orden (+5 / -5)">O</th>
              </tr>
            </thead>
            <tbody id="daily-tbody" class="divide-y divide-slate-200 text-sm"><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">1.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Leonidas</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntv9m', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lntv9m')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lntv9m', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lntv9m', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">2.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Boutayna</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnxz0y', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnxz0y')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnxz0y', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnxz0y', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">3.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Damian</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7ia6', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0ln7ia6')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0ln7ia6', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0ln7ia6', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">4.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Leire</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrss3', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnrss3')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnrss3', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnrss3', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">5.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Aina</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnwbcc', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnwbcc')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnwbcc', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnwbcc', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">6.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Andreu</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnuviw', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnuviw')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnuviw', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnuviw', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">7.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Madisson</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnghwm', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnghwm')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnghwm', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnghwm', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">8.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Hamza</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnbzan', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnbzan')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnbzan', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnbzan', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">9.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Eliana</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln489y', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0ln489y')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0ln489y', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0ln489y', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">10.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Andy</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lng6sy', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lng6sy')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lng6sy', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lng6sy', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">11.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Danna</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnw75k', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnw75k')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnw75k', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnw75k', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">12.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Aaron</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnmv1l', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnmv1l')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnmv1l', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnmv1l', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">13.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Gael</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lntg2o', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lntg2o')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lntg2o', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lntg2o', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">14.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Laia</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnx0bw', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnx0bw')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnx0bw', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnx0bw', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">15.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Jeidhel</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnyijr', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnyijr')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnyijr', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnyijr', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">16.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Anahy</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh5dp', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnh5dp')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnh5dp', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnh5dp', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">17.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Kloe</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnh7zo', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnh7zo')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnh7zo', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnh7zo', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">18.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Aryan</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lns1bh', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lns1bh')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lns1bh', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lns1bh', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">19.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Marianna</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnetx6', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnetx6')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnetx6', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnetx6', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">20.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Elsa</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnr586', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnr586')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnr586', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnr586', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">21.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Erick</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnrds7', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnrds7')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnrds7', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnrds7', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-slate-50/80 hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-slate-50/80 z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">22.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Dulce</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0ln7yhs', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0ln7yhs')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0ln7yhs', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0ln7yhs', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr><tr class="bg-white hover:bg-blue-50/40 transition-colors">
          <td class="py-2.5 px-4 sticky left-0 bg-white z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">23.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">Alexis</span>
              </div>
              <span title="Nivel actual: Inicial (0-54 p) (0/4 D · 0/3 E · 0/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 bg-slate-100 text-slate-700 border-slate-300">🌱</span>
            </div>
          </td>
          
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Lunes', 'D')" title="Lunes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Lunes', 'E')" title="Lunes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Lunes', 'O')" title="Lunes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Martes', 'D')" title="Martes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Martes', 'E')" title="Martes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Martes', 'O')" title="Martes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Miércoles', 'D')" title="Miércoles - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Miércoles', 'E')" title="Miércoles - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Miércoles', 'O')" title="Miércoles - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Jueves', 'D')" title="Jueves - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Jueves', 'E')" title="Jueves - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Jueves', 'O')" title="Jueves - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l-2 border-slate-300">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Viernes', 'D')" title="Viernes - Deberes: 1 toque (+10), 2 toques (-10), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Viernes', 'E')" title="Viernes - Estudio: 1 toque (+15), 2 toques (-15), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
              <td class="py-2 px-1 text-center border-l border-slate-200/70">
                <button onclick="toggleHabitCell('st_mx6fa0lnkkxd', 'Viernes', 'O')" title="Viernes - Orden: 1 toque (+5), 2 toques (-5), 3 toques (vacío)" class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200">
                  ·
                </button>
              </td>
            
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('st_mx6fa0lnkkxd')" title="Racha semanal (+20 puntos)" class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50">
              🔥 0
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('st_mx6fa0lnkkxd', -5)" title="Ajuste manual -5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base bg-indigo-50 text-indigo-800 border border-indigo-200">
                0
              </span>
              <button onclick="adjustManual('st_mx6fa0lnkkxd', 5)" title="Ajuste manual +5 pts" class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        </tr></tbody>
          </table>
        </div>

        <!-- Leyenda de Niveles Semanales y Resumen de Objetivo Conseguido -->
        <div class="bg-slate-50 border-t border-slate-200 px-4 sm:px-6 py-4 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
          <div class="flex flex-wrap items-center gap-2 text-xs font-bold">
            <span class="text-slate-600 uppercase tracking-wider mr-1">Niveles semanales:</span>
            <span class="px-2.5 py-1 rounded-full bg-slate-100 text-slate-700 border border-slate-300">🌱 Inicial (0-54 p)</span>
            <span class="px-2.5 py-1 rounded-full bg-sky-100 text-sky-800 border border-sky-300">🧭 En camino (55-109 p)</span>
            <span class="px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800 border border-emerald-300">🎯 Meta 110p (110-149 p)</span>
            <span class="px-2.5 py-1 rounded-full bg-amber-100 text-amber-800 border border-amber-300">⭐ Estrella (150-170 p)</span>
          </div>

          <div id="daily-goal-summary" class="flex flex-wrap items-center gap-2 text-xs font-extrabold">
          <span class="px-3 py-1.5 rounded-xl bg-emerald-50 text-emerald-800 border border-emerald-200">
            ✅ Objetivo conseguido: <strong>0</strong> de <strong>23</strong> alumnos
          </span>
          <span class="px-3 py-1.5 rounded-xl bg-slate-100 text-slate-600 border border-slate-200">
            ⏳ Pendientes: <strong>23</strong>
          </span>
        </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- PESTAÑA 2: CLASIFICACIÓN SEMANA (PODIO, DESGLOSE D/E/O Y REINICIO)  -->
    <!-- =================================================================== -->
    <section id="view-weekly" class="hidden space-y-6">

      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs flex flex-wrap items-center justify-between gap-3">
        <div>
          <h2 class="font-display text-lg font-bold text-slate-800">🏆 Clasificación Semanal</h2>
          <p class="text-xs text-slate-500">
            Objetivo mínimo: <strong>110 pts</strong> con al menos <strong>4D · 3E · 5O</strong>. Al reiniciar la semana, los puntos semanales se suman a la General.
          </p>
        </div>
        <button onclick="confirmNewWeek()" class="no-print px-4 py-2.5 rounded-xl bg-orange-600 hover:bg-orange-700 text-white text-xs sm:text-sm font-bold shadow-sm transition flex items-center gap-2 cursor-pointer">
          <i class="fa-solid fa-arrows-rotate"></i>
          <span>🔄 Nueva semana / Reiniciar semana</span>
        </button>
      </div>

      <!-- Podio Semanal Top 3 -->
      <div class="bg-gradient-to-b from-blue-950 via-indigo-950 to-slate-900 rounded-3xl p-6 sm:p-8 text-white shadow-lg">
        <div class="text-center mb-6">
          <span class="inline-block px-3 py-1 rounded-full bg-amber-400/20 text-amber-300 border border-amber-400/30 text-xs font-bold uppercase tracking-wider mb-1.5">
            Podio de la Semana
          </span>
          <h3 class="font-display text-2xl sm:text-3xl font-bold">Líderes Semanales</h3>
        </div>
        <div id="weekly-podium" class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-6 items-end max-w-4xl mx-auto"><div class="order-2 md:order-1 md:min-h-[160px] border-slate-300/50 bg-white/10 rounded-2xl border p-4 flex flex-col items-center justify-between text-center">
            <div class="opacity-50 text-3xl">🥈</div>
            <div class="opacity-50 text-xs font-bold uppercase">2.º Puesto</div>
            <div class="opacity-40 text-sm font-bold">0 pts</div>
          </div><div class="order-1 md:order-2 md:min-h-[200px] border-amber-400 bg-amber-400/20 ring-2 ring-amber-400/50 rounded-2xl border p-4 flex flex-col items-center justify-between text-center">
            <div class="opacity-50 text-3xl">🥇</div>
            <div class="opacity-50 text-xs font-bold uppercase">1.er Puesto</div>
            <div class="opacity-40 text-sm font-bold">0 pts</div>
          </div><div class="order-3 md:order-3 md:min-h-[145px] border-orange-300/50 bg-white/10 rounded-2xl border p-4 flex flex-col items-center justify-between text-center">
            <div class="opacity-50 text-3xl">🥉</div>
            <div class="opacity-50 text-xs font-bold uppercase">3.er Puesto</div>
            <div class="opacity-40 text-sm font-bold">0 pts</div>
          </div></div>
      </div>

      <!-- Tabla Clasificación Semana -->
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-100/80 text-slate-600 text-xs uppercase tracking-wider border-b border-slate-200">
                <th class="py-3.5 px-4 text-center w-20">Puesto</th>
                <th class="py-3.5 px-4 min-w-[160px]">Alumno / Alumna</th>
                <th class="py-3.5 px-4 text-center w-44">Hábitos (D/4 · E/3 · O/5)</th>
                <th class="py-3.5 px-4 min-w-[180px]">Nivel Semanal</th>
                <th class="py-3.5 px-4 min-w-[200px]">Progreso Meta (110 p)</th>
                <th class="py-3.5 px-6 text-right w-32">Puntos</th>
              </tr>
            </thead>
            <tbody id="weekly-ranking-tbody" class="divide-y divide-slate-100 text-sm sm:text-base"><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">1.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Aaron</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">2.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Aina</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">3.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Alexis</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">4.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Anahy</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">5.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Andreu</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">6.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Andy</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">7.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Aryan</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">8.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Boutayna</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">9.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Damian</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">10.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Danna</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">11.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Dulce</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">12.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Eliana</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">13.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Elsa</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">14.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Erick</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">15.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Gael</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">16.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Hamza</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">17.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Jeidhel</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">18.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Kloe</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">19.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Laia</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">20.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Leire</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">21.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Leonidas</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">22.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Madisson</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr><tr class="hover:bg-slate-50">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">23.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>Marianna</span>
              
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="">D:0/4</span> ·
            <span class="">E:0/3</span> ·
            <span class="">O:0/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold bg-slate-100 text-slate-700 border-slate-300">
              🌱 Inicial (0-54 p)
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full bg-slate-400 transition-all duration-300" style="width: 0%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">0%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            0 <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        </tr></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- PESTAÑA 3: CLASIFICACIÓN GENERAL (FIJA)                             -->
    <!-- =================================================================== -->
    <section id="view-general" class="hidden space-y-6">
      
      <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-2xs flex flex-wrap items-center justify-between gap-3">
        <div>
          <h2 class="font-display text-lg font-bold text-slate-800">👑 Clasificación General (Fija del Curso)</h2>
          <p class="text-xs text-slate-500">
            Aquí se acumulan permanentemente los puntos cerrados de cada semana + los puntos de la semana en curso. <strong>No se borra al reiniciar la semana.</strong>
          </p>
        </div>
        <button onclick="confirmResetGeneral()" class="no-print px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 hover:bg-rose-50 text-slate-600 hover:text-rose-700 text-xs font-bold transition cursor-pointer">
          Reiniciar General (Nuevo Curso)
        </button>
      </div>

      <!-- Podio General Top 3 -->
      <div class="bg-gradient-to-b from-purple-950 via-indigo-950 to-slate-900 rounded-3xl p-6 sm:p-8 text-white shadow-lg">
        <div class="text-center mb-6">
          <span class="inline-block px-3 py-1 rounded-full bg-purple-400/20 text-purple-200 border border-purple-400/30 text-xs font-bold uppercase tracking-wider mb-1.5">
            Acumulado Permanente
          </span>
          <h3 class="font-display text-2xl sm:text-3xl font-bold">Campeones de la Liga General</h3>
        </div>
        <div id="general-podium" class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-6 items-end max-w-4xl mx-auto"><div class="order-2 md:order-1 md:min-h-[160px] border-slate-300/50 bg-white/10 rounded-2xl border p-4 flex flex-col items-center justify-between text-center">
            <div class="opacity-50 text-3xl">🥈</div>
            <div class="opacity-50 text-xs font-bold uppercase">2.º Puesto</div>
            <div class="opacity-40 text-sm font-bold">0 pts totales</div>
          </div><div class="order-1 md:order-2 md:min-h-[200px] border-amber-400 bg-amber-400/20 ring-2 ring-amber-400/50 rounded-2xl border p-4 flex flex-col items-center justify-between text-center">
            <div class="opacity-50 text-3xl">🥇</div>
            <div class="opacity-50 text-xs font-bold uppercase">1.er Puesto</div>
            <div class="opacity-40 text-sm font-bold">0 pts totales</div>
          </div><div class="order-3 md:order-3 md:min-h-[145px] border-orange-300/50 bg-white/10 rounded-2xl border p-4 flex flex-col items-center justify-between text-center">
            <div class="opacity-50 text-3xl">🥉</div>
            <div class="opacity-50 text-xs font-bold uppercase">3.er Puesto</div>
            <div class="opacity-40 text-sm font-bold">0 pts totales</div>
          </div></div>
      </div>

      <!-- Tabla Clasificación General -->
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-100/80 text-slate-600 text-xs uppercase tracking-wider border-b border-slate-200">
                <th class="py-3.5 px-4 text-center w-20">Puesto</th>
                <th class="py-3.5 px-4 min-w-[170px]">Alumno / Alumna</th>
                <th class="py-3.5 px-4 text-center w-40">Acumulado Anterior</th>
                <th class="py-3.5 px-4 text-center w-40">Semana Actual</th>
                <th class="py-3.5 px-6 text-right w-40">Total General</th>
              </tr>
            </thead>
            <tbody id="general-ranking-tbody" class="divide-y divide-slate-100 text-sm sm:text-base"><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">1.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Aaron</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">2.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Aina</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">3.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Alexis</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">4.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Anahy</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">5.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Andreu</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">6.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Andy</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">7.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Aryan</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">8.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Boutayna</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">9.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Damian</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">10.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Danna</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">11.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Dulce</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">12.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Eliana</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">13.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Elsa</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">14.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Erick</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">15.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Gael</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">16.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Hamza</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">17.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Jeidhel</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">18.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Kloe</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">19.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Laia</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">20.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Leire</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">21.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Leonidas</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">22.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Madisson</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr><tr class="hover:bg-purple-50/40">
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">23.º</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">Marianna</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">0 pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+0 pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">0 pts</td>
        </tr></tbody>
          </table>
        </div>
      </div>
    </section>

  </main>

  <!-- NOTIFICACIÓN TOAST -->
  <div id="toast-container" class="no-print fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm pointer-events-none"></div>

  <!-- MODAL DE CONFIRMACIÓN -->
  <div id="confirm-modal" class="no-print hidden fixed inset-0 z-50 bg-slate-900/55 backdrop-blur-xs items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border border-slate-200 animate-pop">
      <div class="flex items-start gap-3.5">
        <div id="modal-icon-box" class="w-11 h-11 rounded-2xl bg-amber-100 text-amber-600 flex items-center justify-center text-xl shrink-0">
          <i id="modal-icon" class="fa-solid fa-triangle-exclamation"></i>
        </div>
        <div>
          <h3 id="modal-title" class="font-display text-xl font-bold text-slate-900">Confirmar</h3>
          <p id="modal-desc" class="text-sm text-slate-600 mt-1.5 leading-relaxed"></p>
        </div>
      </div>
      <div class="flex justify-end gap-2.5 mt-6">
        <button onclick="closeConfirmModal()" class="px-4 py-2.5 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-sm font-bold cursor-pointer">
          Cancelar
        </button>
        <button id="modal-confirm-btn" class="px-5 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-bold shadow-sm cursor-pointer">
          Confirmar
        </button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // CONFIGURACIÓN Y CLAVE ÚNICA DE LOCALSTORAGE PARA ESTE GRUPO
    // =========================================================================
    const STORAGE_KEY = 'liga_del_estudio_grupo_primaria_23_v1';

    const DEFAULT_NAMES = [
      'Leonidas', 'Boutayna', 'Damian', 'Leire', 'Aina', 'Andreu',
      'Madisson', 'Hamza', 'Eliana', 'Andy', 'Danna', 'Aaron',
      'Gael', 'Laia', 'Jeidhel', 'Anahy', 'Kloe', 'Aryan',
      'Marianna', 'Elsa', 'Erick', 'Dulce', 'Alexis'
    ];

    const DAYS = ['Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes'];
    const HABITS = [
      { key: 'D', label: 'Deberes', pos: 10, neg: -10 },
      { key: 'E', label: 'Estudio', pos: 15, neg: -15 },
      { key: 'O', label: 'Orden',   pos: 5,  neg: -5  }
    ];

    let appState = {
      currentTab: 'daily',
      weekLabel: 'Semana 1 — Lunes a Viernes',
      privacyMode: false,
      soundEnabled: true,
      students: []
      // Cada alumno: { id, name, days: { Lunes: {D:0,E:0,O:0}, ... }, racha: false, manualAdj: 0, generalBase: 0 }
      // Estado de celda: 0 = vacío, 1 = positivo, -1 = negativo
    };

    function createEmptyDays() {
      const obj = {};
      DAYS.forEach(d => {
        obj[d] = { D: 0, E: 0, O: 0 };
      });
      return obj;
    }

    function createStudent(name) {
      return {
        id: 'st_' + Date.now().toString(36) + Math.random().toString(36).slice(2, 6),
        name: name.trim(),
        days: createEmptyDays(),
        racha: false,
        manualAdj: 0,
        generalBase: 0
      };
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.students) && parsed.students.length > 0) {
            appState = {
              currentTab: parsed.currentTab || 'daily',
              weekLabel: parsed.weekLabel || 'Semana 1 — Lunes a Viernes',
              privacyMode: !!parsed.privacyMode,
              soundEnabled: parsed.soundEnabled !== undefined ? parsed.soundEnabled : true,
              students: parsed.students.map(s => ({
                id: s.id || createStudent(s.name || 'Alumno').id,
                name: s.name || 'Alumno',
                days: s.days || createEmptyDays(),
                racha: !!s.racha,
                manualAdj: typeof s.manualAdj === 'number' ? s.manualAdj : 0,
                generalBase: typeof s.generalBase === 'number' ? s.generalBase : 0
              }))
            };
            return;
          }
        }
      } catch (e) {
        console.error('Error leyendo localStorage:', e);
      }
      appState.students = DEFAULT_NAMES.map(n => createStudent(n));
      saveState();
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {
        console.error('Error guardando en localStorage:', e);
      }
    }

    // =========================================================================
    // CÁLCULOS SEMANALES, OBJETIVO MÍNIMO (4D · 3E · 5O = 110 P) Y GENERAL
    // =========================================================================
    function getStudentMetrics(student) {
      let dPos = 0, ePos = 0, oPos = 0;
      let rawPoints = 0;

      DAYS.forEach(day => {
        const cell = student.days?.[day] || { D: 0, E: 0, O: 0 };
        if (cell.D === 1) { dPos++; rawPoints += 10; }
        else if (cell.D === -1) { rawPoints -= 10; }

        if (cell.E === 1) { ePos++; rawPoints += 15; }
        else if (cell.E === -1) { rawPoints -= 15; }

        if (cell.O === 1) { oPos++; rawPoints += 5; }
        else if (cell.O === -1) { rawPoints -= 5; }
      });

      if (student.racha) rawPoints += 20;
      rawPoints += (student.manualAdj || 0);

      // Puntuación semanal acotada entre 0 y 170
      const weeklyPoints = Math.max(0, Math.min(170, rawPoints));

      // Objetivo mínimo semanal: >=110 puntos y cumplir al menos 4D, 3E y 5O
      const goalMet = weeklyPoints >= 110 && dPos >= 4 && ePos >= 3 && oPos >= 5;

      // Total general fijo = puntos cerrados de semanas anteriores + semana actual
      const generalTotal = (student.generalBase || 0) + weeklyPoints;

      return {
        dPos,
        ePos,
        oPos,
        weeklyPoints,
        goalMet,
        generalTotal
      };
    }

    function getWeeklyLevel(points) {
      if (points >= 150) {
        return { emoji: '⭐', name: 'Estrella (150-170 p)', badge: 'bg-amber-100 text-amber-800 border-amber-300', bar: 'bg-amber-500' };
      } else if (points >= 110) {
        return { emoji: '🎯', name: 'Meta 110p (110-149 p)', badge: 'bg-emerald-100 text-emerald-800 border-emerald-300', bar: 'bg-emerald-500' };
      } else if (points >= 55) {
        return { emoji: '🧭', name: 'En camino (55-109 p)', badge: 'bg-sky-100 text-sky-800 border-sky-300', bar: 'bg-sky-500' };
      } else {
        return { emoji: '🌱', name: 'Inicial (0-54 p)', badge: 'bg-slate-100 text-slate-700 border-slate-300', bar: 'bg-slate-400' };
      }
    }

    function formatDisplayName(name) {
      if (!appState.privacyMode) return name;
      return name.trim().slice(0, 2).toUpperCase() + '.';
    }

    // =========================================================================
    // INTERACCIONES TÁCTILES (1 TOQUE +, 2 TOQUES -, 3 TOQUES VACÍO)
    // =========================================================================
    function toggleHabitCell(studentId, day, habitKey) {
      const student = appState.students.find(s => s.id === studentId);
      if (!student) return;
      if (!student.days[day]) student.days[day] = { D: 0, E: 0, O: 0 };

      const curr = student.days[day][habitKey] || 0;
      // Ciclo: 0 (vacío) -> 1 (positivo) -> -1 (negativo) -> 0 (vacío)
      const next = curr === 0 ? 1 : (curr === 1 ? -1 : 0);
      student.days[day][habitKey] = next;

      playSound(next);
      saveState();
      renderAll();
    }

    function toggleRacha(studentId) {
      const student = appState.students.find(s => s.id === studentId);
      if (!student) return;
      student.racha = !student.racha;
      playSound(student.racha ? 2 : 0);
      saveState();
      renderAll();
      if (student.racha) {
        showToast(`🔥 Racha semanal (+20 pts) activada para ${formatDisplayName(student.name)}`, 'positive');
      }
    }

    function adjustManual(studentId, delta) {
      const student = appState.students.find(s => s.id === studentId);
      if (!student) return;
      student.manualAdj = (student.manualAdj || 0) + delta;
      playSound(delta > 0 ? 1 : -1);
      saveState();
      renderAll();
    }

    function addStudent() {
      const input = document.getElementById('new-student-input');
      const name = input.value.trim();
      if (!name) return;
      appState.students.push(createStudent(name));
      input.value = '';
      saveState();
      renderAll();
      showToast(`${name} añadido a la lista`, 'info');
    }

    // =========================================================================
    // NUEVA SEMANA / REINICIAR SEMANA (SUMA A GENERAL Y LIMPIA L-V)
    // =========================================================================
    function confirmNewWeek() {
      openConfirmModal({
        title: '¿Nueva semana / Reiniciar semana?',
        desc: 'Los puntos conseguidos esta semana se sumarán y guardarán en la Clasificación General (Fija), y las casillas de Lunes a Viernes + Racha volverán a 0 para empezar la nueva semana.',
        confirmText: 'Sí, cerrar semana y sumar a General',
        confirmClass: 'bg-orange-600 hover:bg-orange-700',
        onConfirm: () => {
          appState.students.forEach(s => {
            const metrics = getStudentMetrics(s);
            s.generalBase = (s.generalBase || 0) + metrics.weeklyPoints;
            s.days = createEmptyDays();
            s.racha = false;
            s.manualAdj = 0;
          });
          saveState();
          renderAll();
          showToast('¡Puntos sumados a la Clasificación General y semana reiniciada!', 'positive');
        }
      });
    }

    function confirmResetGeneral() {
      openConfirmModal({
        title: '¿Reiniciar la Clasificación General?',
        desc: 'Esta acción pondrá a 0 el acumulado histórico de todo el curso (útil al iniciar un nuevo curso escolar).',
        confirmText: 'Sí, poner General a 0',
        confirmClass: 'bg-rose-600 hover:bg-rose-700',
        onConfirm: () => {
          appState.students.forEach(s => {
            s.generalBase = 0;
          });
          saveState();
          renderAll();
          showToast('Clasificación General reiniciada a 0', 'info');
        }
      });
    }

    // =========================================================================
    // UTILIDADES SUPERIORES: PRIVACIDAD, COPIAS .JSON Y DESCARGAR WEB .HTML
    // =========================================================================
    function togglePrivacyMode() {
      appState.privacyMode = !appState.privacyMode;
      saveState();
      updatePrivacyButton();
      renderAll();
      showToast(appState.privacyMode ? 'Modo Iniciales activado (2 letras)' : 'Nombres completos visibles', 'info');
    }

    function updatePrivacyButton() {
      const btn = document.getElementById('btn-privacy');
      const label = document.getElementById('privacy-label');
      if (appState.privacyMode) {
        btn.className = 'px-3 py-2 rounded-xl border border-indigo-300 bg-indigo-50 text-indigo-800 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer';
        label.textContent = 'Iniciales (ON)';
      } else {
        btn.className = 'px-3 py-2 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-slate-700 text-xs font-bold transition flex items-center gap-1.5 cursor-pointer';
        label.textContent = 'Nombres / Iniciales';
      }
    }

    function exportBackupJSON() {
      const dataStr = JSON.stringify(appState, null, 2);
      const blob = new Blob([dataStr], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      const dateTag = new Date().toISOString().slice(0, 10);
      a.href = url;
      a.download = `liga_del_estudio_copia_${dateTag}.json`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('Copia .json descargada con todos los puntos', 'positive');
    }

    function triggerImportBackup() {
      document.getElementById('backup-file-input').click();
    }

    function handleImportBackup(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        try {
          const imported = JSON.parse(e.target.result);
          if (imported && Array.isArray(imported.students)) {
            appState = {
              currentTab: imported.currentTab || 'daily',
              weekLabel: imported.weekLabel || 'Semana 1 — Lunes a Viernes',
              privacyMode: !!imported.privacyMode,
              soundEnabled: imported.soundEnabled !== undefined ? imported.soundEnabled : true,
              students: imported.students
            };
            document.getElementById('week-label-input').value = appState.weekLabel;
            saveState();
            updatePrivacyButton();
            updateSoundIcon();
            switchTab(appState.currentTab);
            showToast('¡Copia cargada correctamente!', 'positive');
          } else {
            showToast('El archivo seleccionado no es una copia válida', 'negative');
          }
        } catch (err) {
          showToast('Error al leer el archivo .json', 'negative');
        }
        event.target.value = '';
      };
      reader.readAsText(file);
    }

    function downloadWebHTML() {
      // Guarda el estado actual incrustado en el HTML descargado para abrirlo directo en Chrome
      const docClone = document.documentElement.cloneNode(true);
      const htmlContent = '<!DOCTYPE html>\n' + docClone.outerHTML;
      const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'Liga_del_Estudio.html';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('Archivo Liga_del_Estudio.html descargado para Chrome', 'info');
    }

    function copyFullCodeToClipboard() {
      const docClone = document.documentElement.cloneNode(true);
      const htmlContent = '<!DOCTYPE html>\n' + docClone.outerHTML;
      const textarea = document.createElement('textarea');
      textarea.value = htmlContent;
      textarea.setAttribute('readonly', '');
      textarea.style.position = 'fixed';
      textarea.style.left = '-9999px';
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand('copy');
        showToast('¡Código HTML copiado! Pégalo en GitHub (Cmd+V / Ctrl+V)', 'positive');
      } catch (err) {
        showToast('No se pudo copiar automáticamente; usa Descargar Web', 'negative');
      }
      document.body.removeChild(textarea);
    }

    // =========================================================================
    // SONIDO Y NOTIFICACIONES
    // =========================================================================
    function playSound(stateVal) {
      if (!appState.soundEnabled || typeof Tone === 'undefined') return;
      try {
        if (Tone.context.state !== 'running') Tone.start();
        const synth = new Tone.Synth({
          oscillator: { type: 'triangle' },
          envelope: { attack: 0.01, decay: 0.09, sustain: 0.02, release: 0.15 }
        }).toDestination();
        synth.volume.value = -12;

        if (stateVal === 2) {
          synth.triggerAttackRelease('C5', '16n');
          setTimeout(() => synth.triggerAttackRelease('G5', '8n'), 70);
        } else if (stateVal === 1) {
          synth.triggerAttackRelease('E5', '16n');
        } else if (stateVal === -1) {
          synth.triggerAttackRelease('C4', '16n');
        } else {
          synth.triggerAttackRelease('A4', '32n');
        }
      } catch (e) {}
    }

    function toggleSound() {
      appState.soundEnabled = !appState.soundEnabled;
      saveState();
      updateSoundIcon();
      showToast(appState.soundEnabled ? 'Sonido activado' : 'Sonido silenciado', 'info');
    }

    function updateSoundIcon() {
      const icon = document.getElementById('sound-icon');
      icon.className = appState.soundEnabled
        ? 'fa-solid fa-volume-high text-blue-600 text-sm'
        : 'fa-solid fa-volume-xmark text-slate-400 text-sm';
    }

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const colors = {
        positive: 'bg-emerald-600 text-white border-emerald-500',
        negative: 'bg-rose-600 text-white border-rose-500',
        info: 'bg-slate-800 text-white border-slate-700'
      };
      el.className = `${colors[type] || colors.info} px-4 py-2.5 rounded-2xl shadow-lg border text-xs sm:text-sm font-bold animate-pop pointer-events-auto`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.2s ease';
        setTimeout(() => el.remove(), 220);
      }, 2400);
    }

    // Modal confirmación
    let pendingConfirm = null;
    function openConfirmModal({ title, desc, confirmText, confirmClass, onConfirm }) {
      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-desc').textContent = desc;
      const btn = document.getElementById('modal-confirm-btn');
      btn.textContent = confirmText;
      btn.className = `px-5 py-2.5 rounded-xl text-white text-sm font-bold shadow-sm cursor-pointer ${confirmClass}`;
      pendingConfirm = onConfirm;
      const modal = document.getElementById('confirm-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeConfirmModal() {
      const modal = document.getElementById('confirm-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      pendingConfirm = null;
    }

    document.getElementById('modal-confirm-btn').addEventListener('click', () => {
      if (pendingConfirm) pendingConfirm();
      closeConfirmModal();
    });

    // =========================================================================
    // NAVEGACIÓN ENTRE PESTAÑAS Y RENDERIZADO
    // =========================================================================
    function switchTab(tab) {
      appState.currentTab = tab;
      saveState();

      ['daily', 'weekly', 'general'].forEach(t => {
        document.getElementById('view-' + t).classList.toggle('hidden', t !== tab);
        const btn = document.getElementById('tab-btn-' + t);
        if (t === tab) {
          btn.className = 'py-2.5 px-4 rounded-xl font-display font-bold text-sm sm:text-base transition flex items-center justify-center gap-2 bg-blue-600 text-white shadow-sm cursor-pointer';
        } else {
          btn.className = 'py-2.5 px-4 rounded-xl font-display font-bold text-sm sm:text-base transition flex items-center justify-center gap-2 text-slate-700 hover:bg-white/80 cursor-pointer';
        }
      });

      if (tab === 'weekly' && typeof confetti === 'function') {
        const hasLeader = appState.students.some(s => getStudentMetrics(s).weeklyPoints > 0);
        if (hasLeader) {
          confetti({ particleCount: 45, spread: 60, origin: { y: 0.65 } });
        }
      }

      renderAll();
    }

    function escapeHtml(str) {
      const div = document.createElement('div');
      div.textContent = str;
      return div.innerHTML;
    }

    function renderAll() {
      renderDailyTable();
      renderWeeklyView();
      renderGeneralView();
    }

    // 1. Renderizar Tabla de Registro Diario (Lunes a Viernes en columnas individuales D | E | O)
    function renderDailyTable() {
      const tbody = document.getElementById('daily-tbody');
      if (!tbody) return;
      tbody.innerHTML = '';
      let achievedCount = 0;

      appState.students.forEach((student, idx) => {
        const metrics = getStudentMetrics(student);
        const level = getWeeklyLevel(metrics.weeklyPoints);
        if (metrics.goalMet) achievedCount++;
        const displayName = formatDisplayName(student.name);
        const rowBg = idx % 2 === 0 ? 'bg-white' : 'bg-slate-50/80';

        let dayCellsHtml = '';
        DAYS.forEach(day => {
          const cell = student.days?.[day] || { D: 0, E: 0, O: 0 };
          HABITS.forEach((habit, hIdx) => {
            const val = cell[habit.key] || 0;
            const borderClass = hIdx === 0 ? 'border-l-2 border-slate-300' : 'border-l border-slate-200/70';

            let btnStyle = 'bg-slate-100/80 hover:bg-slate-200 text-slate-400 border-slate-200';
            let btnContent = '·';
            if (val === 1) {
              btnStyle = 'bg-emerald-500 hover:bg-emerald-600 text-white border-emerald-600 shadow-2xs';
              btnContent = `+${habit.pos}`;
            } else if (val === -1) {
              btnStyle = 'bg-rose-500 hover:bg-rose-600 text-white border-rose-600 shadow-2xs';
              btnContent = `${habit.neg}`;
            }

            dayCellsHtml += `
              <td class="py-2 px-1 text-center ${borderClass}">
                <button onclick="toggleHabitCell('${student.id}', '${day}', '${habit.key}')"
                        title="${day} - ${habit.label}: 1 toque (+${habit.pos}), 2 toques (${habit.neg}), 3 toques (vacío)"
                        class="cell-btn w-10 h-9 rounded-xl border font-extrabold text-xs flex items-center justify-center mx-auto cursor-pointer ${btnStyle}">
                  ${btnContent}
                </button>
              </td>
            `;
          });
        });

        const tr = document.createElement('tr');
        tr.className = `${rowBg} hover:bg-blue-50/40 transition-colors`;
        tr.innerHTML = `
          <td class="py-2.5 px-4 sticky left-0 ${rowBg} z-10 border-r border-slate-200">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="text-xs font-bold text-slate-400 w-5 shrink-0">${idx + 1}.</span>
                <span class="font-bold text-slate-800 text-sm sm:text-base truncate">${escapeHtml(displayName)}</span>
              </div>
              ${metrics.goalMet
                ? '<span title="Objetivo Mínimo Semanal conseguido (110+ pts y 4D · 3E · 5O)" class="w-7 h-7 rounded-full bg-emerald-500 text-white text-sm flex items-center justify-center shrink-0 shadow-2xs">✅</span>'
                : `<span title="Nivel actual: ${level.name} (${metrics.dPos}/4 D · ${metrics.ePos}/3 E · ${metrics.oPos}/5 O)" class="w-7 h-7 rounded-full border text-sm flex items-center justify-center shrink-0 ${level.badge}">${level.emoji}</span>`
              }
            </div>
          </td>
          ${dayCellsHtml}
          <td class="py-2 px-2 text-center border-l-2 border-slate-300">
            <button onclick="toggleRacha('${student.id}')"
                    title="Racha semanal (+20 puntos)"
                    class="cell-btn px-2.5 py-1.5 rounded-xl border text-xs font-extrabold cursor-pointer ${student.racha ? 'bg-amber-400 text-amber-950 border-amber-500 shadow-2xs' : 'bg-slate-100 text-slate-500 border-slate-200 hover:bg-amber-50'}">
              ${student.racha ? '🔥 +20' : '🔥 0'}
            </button>
          </td>
          <td class="py-2 px-3 text-center border-l-2 border-slate-300">
            <div class="flex items-center justify-center gap-1.5">
              <button onclick="adjustManual('${student.id}', -5)" title="Ajuste manual -5 pts"
                      class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 border border-slate-200 font-bold text-xs cursor-pointer">
                −5
              </button>
              <span class="min-w-[3.4rem] px-2 py-1 rounded-xl font-display font-extrabold text-base ${metrics.goalMet ? 'bg-emerald-100 text-emerald-800 border border-emerald-300' : 'bg-indigo-50 text-indigo-800 border border-indigo-200'}">
                ${metrics.weeklyPoints}
              </span>
              <button onclick="adjustManual('${student.id}', 5)" title="Ajuste manual +5 pts"
                      class="cell-btn w-7 h-7 rounded-lg bg-slate-100 hover:bg-emerald-100 text-slate-600 hover:text-emerald-700 border border-slate-200 font-bold text-xs cursor-pointer">
                +5
              </button>
            </div>
          </td>
        `;
        tbody.appendChild(tr);
      });

      const summaryEl = document.getElementById('daily-goal-summary');
      if (summaryEl) {
        const total = appState.students.length;
        summaryEl.innerHTML = `
          <span class="px-3 py-1.5 rounded-xl bg-emerald-50 text-emerald-800 border border-emerald-200">
            ✅ Objetivo conseguido: <strong>${achievedCount}</strong> de <strong>${total}</strong> alumnos
          </span>
          <span class="px-3 py-1.5 rounded-xl bg-slate-100 text-slate-600 border border-slate-200">
            ⏳ Pendientes: <strong>${total - achievedCount}</strong>
          </span>
        `;
      }
    }

    // 2. Renderizar Clasificación Semana
    function renderWeeklyView() {
      const podiumEl = document.getElementById('weekly-podium');
      const tbody = document.getElementById('weekly-ranking-tbody');
      if (!podiumEl || !tbody) return;

      const sorted = [...appState.students]
        .map(s => ({ student: s, metrics: getStudentMetrics(s) }))
        .sort((a, b) => b.metrics.weeklyPoints - a.metrics.weeklyPoints || a.student.name.localeCompare(b.student.name, 'es'));

      renderPodiumCards(podiumEl, sorted.map(item => ({
        name: formatDisplayName(item.student.name),
        points: item.metrics.weeklyPoints,
        subtitle: item.metrics.goalMet ? '🎯 Objetivo cumplido' : getWeeklyLevel(item.metrics.weeklyPoints).name
      })), 'pts');

      tbody.innerHTML = '';
      sorted.forEach((item, idx) => {
        const { student, metrics } = item;
        const rank = idx + 1;
        const level = getWeeklyLevel(metrics.weeklyPoints);
        const pct = Math.min(100, Math.round((metrics.weeklyPoints / 110) * 100));
        const medal = rank === 1 && metrics.weeklyPoints > 0 ? '🥇' : (rank === 2 && metrics.weeklyPoints > 0 ? '🥈' : (rank === 3 && metrics.weeklyPoints > 0 ? '🥉' : `${rank}.º`));

        const tr = document.createElement('tr');
        tr.className = metrics.goalMet ? 'bg-emerald-50/40 hover:bg-emerald-50/70' : 'hover:bg-slate-50';
        tr.innerHTML = `
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">${medal}</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">
            <div class="flex items-center gap-2 flex-wrap">
              <span>${escapeHtml(formatDisplayName(student.name))}</span>
              ${metrics.goalMet ? '<span class="px-2.5 py-0.5 rounded-full bg-emerald-600 text-white text-xs font-extrabold">🎯 Objetivo</span>' : ''}
            </div>
          </td>
          <td class="py-3.5 px-4 text-center font-mono text-xs font-bold text-slate-700">
            <span class="${metrics.dPos >= 4 ? 'text-emerald-600' : ''}">D:${metrics.dPos}/4</span> ·
            <span class="${metrics.ePos >= 3 ? 'text-emerald-600' : ''}">E:${metrics.ePos}/3</span> ·
            <span class="${metrics.oPos >= 5 ? 'text-emerald-600' : ''}">O:${metrics.oPos}/5</span>
          </td>
          <td class="py-3.5 px-4">
            <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full border text-xs font-bold ${level.badge}">
              ${level.emoji} ${level.name}
            </span>
          </td>
          <td class="py-3.5 px-4">
            <div class="flex items-center gap-2">
              <div class="flex-1 h-3 bg-slate-200 rounded-full overflow-hidden">
                <div class="h-full ${level.bar} transition-all duration-300" style="width: ${pct}%"></div>
              </div>
              <span class="text-xs font-bold text-slate-600 w-10 text-right">${pct}%</span>
            </div>
          </td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-indigo-700">
            ${metrics.weeklyPoints} <span class="text-xs font-sans text-slate-400">/ 170</span>
          </td>
        `;
        tbody.appendChild(tr);
      });
    }

    // 3. Renderizar Clasificación General (Fija)
    function renderGeneralView() {
      const podiumEl = document.getElementById('general-podium');
      const tbody = document.getElementById('general-ranking-tbody');
      if (!podiumEl || !tbody) return;

      const sorted = [...appState.students]
        .map(s => ({ student: s, metrics: getStudentMetrics(s) }))
        .sort((a, b) => b.metrics.generalTotal - a.metrics.generalTotal || a.student.name.localeCompare(b.student.name, 'es'));

      renderPodiumCards(podiumEl, sorted.map(item => ({
        name: formatDisplayName(item.student.name),
        points: item.metrics.generalTotal,
        subtitle: `Base: ${item.student.generalBase || 0} + Sem: ${item.metrics.weeklyPoints}`
      })), 'pts totales');

      tbody.innerHTML = '';
      sorted.forEach((item, idx) => {
        const { student, metrics } = item;
        const rank = idx + 1;
        const medal = rank === 1 && metrics.generalTotal > 0 ? '👑' : (rank === 2 && metrics.generalTotal > 0 ? '🥈' : (rank === 3 && metrics.generalTotal > 0 ? '🥉' : `${rank}.º`));

        const tr = document.createElement('tr');
        tr.className = 'hover:bg-purple-50/40';
        tr.innerHTML = `
          <td class="py-3.5 px-4 text-center font-display font-bold text-lg">${medal}</td>
          <td class="py-3.5 px-4 font-bold text-slate-800">${escapeHtml(formatDisplayName(student.name))}</td>
          <td class="py-3.5 px-4 text-center font-semibold text-slate-600">${student.generalBase || 0} pts</td>
          <td class="py-3.5 px-4 text-center font-semibold text-blue-600">+${metrics.weeklyPoints} pts</td>
          <td class="py-3.5 px-6 text-right font-display font-extrabold text-xl text-purple-700">${metrics.generalTotal} pts</td>
        `;
        tbody.appendChild(tr);
      });
    }

    function renderPodiumCards(container, topList, unitLabel) {
      container.innerHTML = '';
      const slots = [
        { idx: 1, medal: '🥈', title: '2.º Puesto', order: 'order-2 md:order-1', height: 'md:min-h-[160px]', border: 'border-slate-300/50 bg-white/10' },
        { idx: 0, medal: '🥇', title: '1.er Puesto', order: 'order-1 md:order-2', height: 'md:min-h-[200px]', border: 'border-amber-400 bg-amber-400/20 ring-2 ring-amber-400/50' },
        { idx: 2, medal: '🥉', title: '3.er Puesto', order: 'order-3 md:order-3', height: 'md:min-h-[145px]', border: 'border-orange-300/50 bg-white/10' }
      ];

      slots.forEach(slot => {
        const entry = topList[slot.idx];
        const card = document.createElement('div');
        card.className = `${slot.order} ${slot.height} ${slot.border} rounded-2xl border p-4 flex flex-col items-center justify-between text-center`;
        if (entry && entry.points > 0) {
          card.innerHTML = `
            <div>
              <div class="text-4xl mb-1">${slot.medal}</div>
              <span class="text-xs font-extrabold uppercase tracking-wider text-amber-200">${slot.title}</span>
            </div>
            <div class="my-2">
              <div class="font-display text-xl font-bold text-white">${escapeHtml(entry.name)}</div>
              <div class="text-xs text-blue-200 mt-0.5">${escapeHtml(entry.subtitle)}</div>
            </div>
            <div class="font-display text-2xl font-extrabold text-amber-300">
              ${entry.points} <span class="text-xs font-sans font-semibold text-blue-100">${unitLabel}</span>
            </div>
          `;
        } else {
          card.innerHTML = `
            <div class="opacity-50 text-3xl">${slot.medal}</div>
            <div class="opacity-50 text-xs font-bold uppercase">${slot.title}</div>
            <div class="opacity-40 text-sm font-bold">0 ${unitLabel}</div>
          `;
        }
        container.appendChild(card);
      });
    }

    window.onload = function() {
      loadState();
      const weekInput = document.getElementById('week-label-input');
      if (weekInput) {
        weekInput.value = appState.weekLabel;
        weekInput.addEventListener('change', (e) => {
          appState.weekLabel = e.target.value.trim() || 'Semana 1 — Lunes a Viernes';
          saveState();
        });
      }
      updatePrivacyButton();
      updateSoundIcon();
      switchTab(appState.currentTab || 'daily');
    };
  </script>

</body></html>
