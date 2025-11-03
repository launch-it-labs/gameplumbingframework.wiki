# Building Custom ViewBindings

**[Home](../../README) > [Documentation](../../README) > [Advanced](../README) > [ViewBindings](INDEX.md) > Custom Bindings**

> **💡 Prerequisites:**
> - [Understanding Props](PROPS.md) - Essential reading
> - [Provided ViewBindings](PROVIDED_BINDINGS.md) - See examples first

You can and should build your own `ViewBindings`.

`ViewBindings` connect data in the `DataStore` to UI. There are a set of basic `ViewBindings` that are provided with GPF. The basic `ViewBindings` are very useful, however sometimes you will need UI for a data structure that there isn't an existing `ViewBinding` for, and it's in those instances where you will want to create your own.

This guide walks you through `FlipButtonVB`, a custom `ViewBinding` included with the [Coin Flipper with Leaderboard project](../../tutorials/coin-flipper-walkthrough.md) project.

`FlipButtonVB` changes the appears and functionality of the Flip button, so it's enabled when the variable "flipping" is False, and disabled when the variable "Flipping" is true.

Here is the full code:
```csharp
public class FlipButtonVB : MonoBehaviour, IPropReceiver
{
    // Props give this ViewBinding a unique view of data from the DataStore
    public Props props { get; set; }

    // A DataPath field enables autocomplete in the Unity Editor
    public DataPath flipping;

    public GameObject Enabled;
    public GameObject Disabled;

    private void Awake()
    {
        // Get our props. Props can be provided from parent objects in the hierarchy
        Props.Inject(this);

        // We want the UI to be updated every time the data changes
        // The change listener will be called whenever the SO changes
        this.props.AddListener<bool>(this.flipping, this.Listener);
    }

    private void Listener(bool isFlipping)
    {
        this.Enabled.SetActive(!isFlipping);
        this.Disabled.SetActive(isFlipping);
    }
}
```
Here, `props` gives us the ability to listen to the `DataStore` for changes to `variable`, and run `Listener` when those changes occur. Infact `Listener` will also be run as soon as the listener is added to `props`. The necessity for each `ViewBinding` to use `props` to gain access to the `DataStore` motivates the preceding line as well:

The rest of the code is straight forward as the `Listener` function simply leverages it's intimate knowledge of the data structure used by `variable` as well as it's intimate knowledge of the UI hierarchy to enable and disable things properly.

To use FlipButtonVB, the "flipping" field needs to be set to `coin.animations.flipping`, which is the location of the variable that dictates whether the coin is flipping or not, based on the CoinSO's value.

The value for `coin.animations.flipping` is set with the following code.  Notice how the datastore allows us to separate code that visualizes state away from the code that determines state.

Here is a snippet from CoinController.cs showing how the DataPath is setup.

```CoinController.cs
[DataPaths]
public class CoinDataPaths
{
...
    [DataPaths.Value(typeof(bool))]
    public const string ANIMATING_FLIP = "coin.animations.flipping";
...
}
```

Here is a snippet from AnimationStateDetector.cs showing how the flipping variable is set.
```AnimationStateDetector.cs
private void Update()
 {
     if (this.anim != null)
     {
         var currentValue = DataStore.Instance.Get<bool>(CoinDataPaths.ANIMATING_FLIP);
         var animState = this.anim.GetCurrentAnimatorStateInfo(0);
         var steady = animState.shortNameHash == this.headsNameHash ||
             (animState.shortNameHash == this.tailsNameHash && animState.normalizedTime >= 0.99f);
         var flipping = !steady;
         if (currentValue != flipping)
         {
             DataStore.Instance.Set(CoinDataPaths.ANIMATING_FLIP, flipping);
         }
     }
 }
```
