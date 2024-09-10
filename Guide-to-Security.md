### [FromClient]

By default, `ServerObject Handlers` will not receive messages from Clients (so they can’t be hijacked). To allow a `Handler` to receive messages from the Client apply the `[FromClient]` attribute to that handler. Sanitize all input from clients. If all messages from `[FromClient]` handlers are properly sanitized, you can trust any other messages from other SO's.

### [Syncable]

By default, `ServerObject` state can not be accessed by a client; however, you can give clients access to state with the `[Syncable]` attribute.

The `ServerObject` below is an example of `[Syncable]` and provides an example of `[FromClient]`:

```csharp
[Syncable]
[Register("coin_player")]
public class CoinPlayerSO : ServerObject
{
    // Set the time it takes to flip a coin (in seconds)
    // Because this value is in the SO, it can be enforced by the server
    public const int FLIP_SECONDS = 1;

    public enum CoinState
    {
        HEADS,
        TAILS,
        FLIPPING
    }
    public CoinState state;

    public int currentStreak = 0;

    public int longestStreak = 0;

    public string username = "Anonymous";

    public class SetUsername : ServerObjectMessage
    {
        public string Username { get; set; }
    }
    [FromClient] // <- [FromClient] allows a user to send this type of message
    private void Handler(SetUsername message)
    {
        this.username = message.Username;
        // Update our user name on the leaderboard
        this.Send(
            CoinLeaderboardSO.MainSoid,
            new CoinLeaderboardSO.SendScore
            {
                Score = longestStreak,
                Username = username
            }
            );
    }

    public class Flip : ServerObjectMessage { }
    [FromClient] // <- [FromClient] allows a user to send this type of message
    private void Handler(Flip message)
    {
        // To prevent bad actors from from flipping faster than the flip time
        // we keep track of the coin state, and don't allow simultaneous flips
        if (this.state != CoinState.FLIPPING)
        {
            this.state = CoinState.FLIPPING;

            // Send the result of the flip to ourselves after a delay
            this.Send(this.Id, new FlipResult(), FLIP_SECONDS);
        }
    }
```

### OAuth

It is highly recommended that you leverage GPF's OAuth integration.

[Now check out our Rock Paper Scissors walkthrough to learn how to build a and integrate with a matchmaker and multiple players](https://github.com/launch-it-labs/gameplumbingframework/wiki/Rock-Paper-Scissors-with-Matchmaker-Walkthrough/)