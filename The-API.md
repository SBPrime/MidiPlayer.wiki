#The API
The MidiPlayer plugin has a simple API that allows you to create your own plugins that are going to play custom music.
[Back to main](https://github.com/SBPrime/MidiPlayer/wiki)

## The main plugin class.
**MidiPlayerMain** is the plugin main class. You should start by obtaining an instance of it. You can do it by calling `MidiPlayerMain.getInstance();` or any other method you see fit.

    public class MidiPlayerMain extends JavaPlugin {
        public static MidiPlayerMain getInstance();
        public MusicPlayer getMusicPlayer();
    }

Use `getInstance()` to obtain an instance of the plugin main class.
Use `getMusicPlayer()` to obtain an instance of the music player class.

## Playing music
To play music you need to use the **MusicPlayer** class. It is responsible for sending music to the players.

    public class MusicPlayer {
        public void playTrack(BaseTrack track);
        public void removeTrack(BaseTrack track);
    }

Use `playTrack(BaseTrack track)` to start playing music from the `track`.
Use `removeTrack(BaseTrack track)` to stop playing music from `track`. 

If the track is not looped it will by automatically removed from the `MusicPlayer` when its finished. When the track is looped you need to remove it manually using `removeTrack` to stop it.

## Loading MIDI files.
To load midi files you need to use the **MidiParser** class. It provides only one static method that loads and parses the MIDI file.

    public class MidiParser {
        public static NoteTrack loadFile(File midiFile);
    }

The result of the `loadFile(File midiFile)` is a instance of **NoteTrack**. This class will contain all the loaded notes or error message why MidiPlayer was unable to load the provided file.

    public class NoteTrack {
        public String getMessage();
        public NoteFrame[] getNotes();
        public boolean isError();
    }

Use `isError()` to check if the result is an error or valid note entry.
Use `getMessage()` to get the error message.
Use `getNotes()` to get the loaded notes.

[Back to main](https://github.com/SBPrime/MidiPlayer/wiki)