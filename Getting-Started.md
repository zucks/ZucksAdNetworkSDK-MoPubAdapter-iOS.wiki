<details>
<summary>Zucks Ad Network MoPub Mediation Adapter is no longer supported.</summary>

# Getting Started

## Prerequisites

- You will need a Zucks Ad Network account.
- You will need a MoPub account.

## Requirements

- iOS 10.0+
- Xcode 12.0+

## Supported Ad formats

- Banner(320x50)
- Medium rectangle(300x250)
- Fullscreen
- Native
- Rewarded video

## Integration Steps

- Creating a Zucks Ad Network Ad Unit
- Setting up MoPub custom network
- Incorporate SDK
    - Incorporate MoPub SDK
    - Incorporate Zucks Ad Network SDK and MoPub mediation adapter

## Creating a Zucks Ad Network Ad Unit

Create a Zucks Ad Network ad unit with reference to <a href="https://github.com/zucks/ZucksAdNetworkDocuments/blob/master/media/dashboard/Zucks-Ad-Network-creating-apps-and-ad-units-en.md" target="_blank">this document.</a>

- To create inventory corresponding to Banner or Medium rectangle 
    - Select `バナー広告` from `広告の種類`.
- To create inventory corresponding to Fullscreen
    - Select `全画面(縦)インタースティシャル` from `広告の種類`.
- To create inventory corresponding to Native
    - select `ネイティブ広告` from `広告の種類`. 
    - Select `ネイティブ標準(114x114)` or `ネイティブビッグバナー(1200x628)` from `枠のサイズ`.
- To create inventory corresponding to Rewarded video
    - See 「リワード広告枠作成の依頼」 on [Zucks Ad Network iOS用SDK導入手順 - リワード広告](https://ms.zucksadnetwork.com/media/sdk/manual/ios/#adReward) and contact us.

## Setting up MoPub custom network

Set up a custom event class to link with Zucks Ad Network on the MoPub dashboard.

1. Open the Networks tab, add a network from "New network" and select the Custom SDK network of Custom networks.
2. Set the following in "Custom Event Class" of Ad Unit for which mediation is to be set.
    - Banner, Medium rectangle : `MPZucksBannerCustomEvent`
    - Fullscreen : `MPZucksFullScreenInterstitialCustomEvent`
    - Native : `MPZucksNativeCustomEvent`
    - Rewarded video : `MPZucksRewardedAdAdapter`
3. Set the Frame ID obtained on Zucks Ad Network dashboard to "Custom Event Class Data" as follows.

        {"frameId":"<Enter your Zucks Frame ID here>"}

<img src="img/mopub_configure_mediation.png">

Refer to the <a href="https://developers.mopub.com/docs/ui/networks/#unsupported-network-setup" target="_blank">MoPub documentation</a> on how to set up a custom network.

## Incorporate MoPub SDK

※ If you have already installed MoPubSDK, go to [Incorporate Zucks Ad Network SDK and MoPub mediation adapter](#incorporate-zucks-ad-network-sdk-and-mopub-mediation-adapter)

Incorporate SDK with reference to <a href="https://developers.mopub.com/docs/ios/getting-started/" target="_blank">this link</a>

## Incorporate Zucks Ad Network SDK and MoPub mediation adapter

### Using CocoaPods

Add the following settings to Podfile

    pod 'ZucksAdNetworkMoPubAdapter'

Then, run the following command

    pod install

### Manually

- Download Zucks Ad Network SDK from <a href="https://github.com/zucks/ZucksAdNetworkSDK-iOS/releases/latest" target="_blank">this link</a>
- Download the MoPub mediation adapter from <a href="https://github.com/zucks/ZucksAdNetworkSDK-MoPubAdapter-iOS/releases/latest" target="_blank">this link</a>
- Add `ZucksAdNetworkSDK.framework` and `libZucksAdNetworkMoPubAdapter.a` to the project

</details>
