# Stream Extender

This manager focuses on custom streams.

# Ext Stream
    public abstract class ExtStream
    {
        public abstract string StreamTitle { get; }
        
        public abstract string StartingAnim { get; }
      
        public abstract List<Playing> NowPlaying { get; }
       
        public abstract bool SetCondition();

        public abstract void SetStreamSettings();

        public abstract UniTask AfterStream();

    }


# Ext Action Stream

    public abstract class ExtActionStream : ExtStream
        {
            protected internal bool isDiscovered = false;

            public abstract string Id { get; }
        
            public abstract TweetType TweetId { get; }

            public abstract AlphaTypeToData LabelData { get; }

            public virtual EgosaMaster.Param SearchResult { get => null; }

            public virtual CmdMaster.Param CommandResult { get => null; }
        }

# Stream Settings 

## SetCustomReactAnim()
## HasEndSplashScreen()
## SetExtWatcingNum()
## SetExtStreamBG()

# Playing List

## AngelTalk()

## AngelTalkToHaters()

## KTalk()

## SuperKTalk()

## SuperKTalk_RepTwice()

## SuperKTalk_RepConvo()

## KusoKTalk()

## SetMobs()

## ReadComments()

## PlaySound()

## PlayEffect()