# Getting Started

## Prerequisites

- You will need a ZucksAdNetwork account.
- You will need a MoPub account.

## Supported platforms

iOS 7.0+

## Supported Ad formats

- Banner Ads(320x50)
- Interstitial(FullScreen) Ads(320x480)
- Native Ads(Custom layout)

## Integration Steps

- Creating a ZucksAdNetwork Ad Unit
- Setting up MoPub custom network
- Incorporate SDK
    - Incorporate MoPub SDK
    - Incorporate ZucksAdNetworkSDK and MoPub mediation adapter

## Creating a ZucksAdNetwork Ad Unit

Create a ZucksAdNetwork ad unit with reference to <a href="https://github.com/zucks/ZucksAdNetworkDocuments/blob/master/media/dashboard/Zucks-Ad-Network-creating-apps-and-ad-units-en.md" target="_blank">this document.</a>

- To create inventory corresponding to Banner (320 x 50), select `バナー広告` from `広告の種類`
- To create inventory corresponding to Fullscreen (320 x 480), select `全画面(縦)インタースティシャル` from `広告の種類`
- To create inventory corresponding to Native(Custom layout), select `ネイティブ広告` from `広告の種類` and select `ネイティブ標準(114x114)` or `ネイティブビッグバナー(1200x628)` from `枠のサイズ`

## Setting up MoPub custom network

Set up a custom event class to link with ZucksAdNetwork on the MoPub dashboard.

1. Open the Networks tab, add a network from "Add a Network" and select the Custom Native Network of Additional Networks.
2. Set the following in "CUSTOM EVENT CLASS" of Ad Unit for which mediation is to be set.
    - Banner : `MPZucksBannerCustomEvent`
    - Interstitial(FullScreen) : `MPZucksFullScreenInterstitialCustomEvent`
    - Native : `MPZucksNativeCustomEvent`
3. Set the Frame ID obtained on Zucks Ad Network dashboard to "CUSTOM EVENT ClASS DATA" as follows.

        {"frameId":"<Enter your Zucks Frame ID here>"}

<img src="img/mopub_configure_mediation.png">

Refer to the <a href="http://www.mopub.com/resources/docs/mopub-ui-account-setup/ad-network-set-up/" target="_blank">MoPub documentation</a> on how to set up a custom network.

## Incorporate MoPub SDK

※ If you have already installed MoPubSDK, go to [Incorporate ZucksAdNetworkSDK and MoPub mediation adapter](#incorporate-zucksadnetworksdk-and-mopub-mediation-adapter)

Incorporate SDK with reference to <a href="https://github.com/mopub/mopub-ios-sdk/wiki/Getting-Started" target="_blank">this link</a>

### Incorporate ZucksAdNetworkSDK and MoPub mediation adapter

#### Using CocoaPods

Add the following settings to Podfile

    pod 'ZucksAdNetworkMoPubAdapter'

Then, run the following command

    pod install

#### Manually

- Download ZucksAdNetworkSDK from <a href="https://github.com/zucks/ZucksAdNetworkSDK-iOS/releases/latest" target="_blank">this link</a>
- Download the MoPub mediation adapter from <a href="https://github.com/zucks/ZucksAdNetworkSDK-MoPubAdapter-iOS/releases/latest" target="_blank">this link</a>
- Add `ZucksAdNetworkSDK.framework` and `ZucksAdNetworkMoPubAdapter.a` to the project

