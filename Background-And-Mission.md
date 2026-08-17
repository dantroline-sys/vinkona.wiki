This project started out as an experiment. The idea was that a small (eg: 9B) language model’s strength is in formulating sentences and appropriate short responses to a well formed context, quickly and with a low hardware requirement. A small model can also reason quite well when it is _presented with facts_ to work with. It turns out that more often than not, provided I gave the model the right context and the right tools, it performed as good as or better than a frontier model, because it was actually faster and more accurate in its replies and doesn’t pretend to know something it doesn’t. 

The challenge now revolves around how to form this context in real time so that it consistently outperforms. An absolute design requirement is to protect the user’s privacy, such that the system should be perfectly usable (after installation) without any network access, with external connections only occurring when absolutely needed. 

The bigger challenge will be in forming long-form answers and to see how far a small language model (eg: 8GB VRAM) can be pushed, or whether swapping to CPU will ultimately be necessary for those more difficult tasks. 

Side quests are in usability and quality of life features, such as coding, music, speech to text/text to speech, image reading/creating/editing, specific file editing (eg: spreadsheets, databases, documents), calendar tools and mobile device connectivity. I eventually want Vinkona/Vinur to replace my cloud AI subscriptions and make it possible for you to do the same.
 
As the project evolves the feature-complete and maturity phase should include:
- **platform independence**, runnable on Linux / Mac / Windows / Android / Apple / BSD
- absolute **ease-of-use** from install and fully automatic adaptive features to adapt to the user’s hardware realities
- no terminal or web browser dependency for vinkona. Full GUI option from the start.
- the ability to freely create, share and import **knowledge bases** (kb’s)
- the ability for Vinkona to **improve itself** without user interaction by writing and improving its toolset locally

