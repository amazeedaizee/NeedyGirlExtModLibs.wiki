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

# Stream Settings 

# Playing List