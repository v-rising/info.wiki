Type: StunConsole


	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.String get_ConsoleDataFolder()
		System.String ConsoleDataFolder = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField
		return ConsoleDataFolder



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void set_ConsoleDataFolder(System.String value)
		Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static Engine.Console.PublicInterface.ConsoleSettingHandler get_Settings()
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField
		return Settings



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void set_Settings(Engine.Console.PublicInterface.ConsoleSettingHandler value)
		 += 8
		Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static Engine.Console.PublicInterface.ConsoleCommandHandler get_Commands()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		return Commands



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void set_Commands(Engine.Console.PublicInterface.ConsoleCommandHandler value)
		 += 16
		Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static Engine.Console.PublicInterface.ConsoleUIHandler get_UI()
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField
		return UI



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void set_UI(Engine.Console.PublicInterface.ConsoleUIHandler value)
		 += 24
		Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static Engine.Console.PublicInterface.ConsoleProfileHandler get_ProfileData()
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField
		return ProfileData



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void set_ProfileData(Engine.Console.PublicInterface.ConsoleProfileHandler value)
		 += 32
		Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void .cctor()
		ulong local0 = 0

		Engine.Console.StunConsole.ResetConsole()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void ResetConsole()
		Engine.Console.PublicInterface.ConsoleUIHandler consoleUIHandler = new Engine.Console.PublicInterface.ConsoleUIHandler()

		consoleUIHandler..ctor()
		 += 24
		Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField = consoleUIHandler
		Engine.Console.PublicInterface.ConsoleSettingHandler consoleSettingHandler = new Engine.Console.PublicInterface.ConsoleSettingHandler()

		consoleSettingHandler..ctor()
		 += 8
		Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField = consoleSettingHandler
		Engine.Console.PublicInterface.ConsoleProfileHandler consoleProfileHandler = new Engine.Console.PublicInterface.ConsoleProfileHandler()

		consoleProfileHandler..ctor()
		 += 32
		Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField = consoleProfileHandler
		Engine.Console.PublicInterface.ConsoleCommandHandler consoleCommandHandler = new Engine.Console.PublicInterface.ConsoleCommandHandler()

		consoleCommandHandler..ctor()
		 += 16
		Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField = consoleCommandHandler



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void RegisterUI(Engine.Console.IConsoleUI consoleUI)
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField

		UI.RegisterUI(consoleUI) //(IConsoleUI consoleUI)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void Configure(System.String consoleDataStorageFolder, System.String defaultProfileName, Engine.Console.ConsoleProfileUsage profileUsage)
		System.Int32 local3 = profileUsage.value__
		Engine.Console.Settings.DefaultSettingManager defaultSettingManager = new Engine.Console.Settings.DefaultSettingManager()
		System.Collections.Generic.Dictionary`2<System.String,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.String>()

		dictionary..ctor()
		defaultSettingManager._Settings = dictionary

		defaultSettingManager..ctor()

		Engine.Console.StunConsole.Configure()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void Configure(System.String consoleDataStorageFolder, System.String defaultProfileName, Engine.Console.ConsoleProfileUsage profileUsage, Engine.Console.Settings.ISettingManager customSettingsManager)
		System.Int32 local4 = profileUsage.value__
		Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField = consoleDataStorageFolder
		System.String ConsoleDataFolder = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField

		System.Boolean boolean = System.IO.Directory.Exists(ConsoleDataFolder) //(String path)

		if (boolean == False)
		    System.String ConsoleDataFolder2 = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(ConsoleDataFolder2) //(String path)
		endif
        

		if (constant53 != 0)
            goto INSN_1856D004F
        endif

		INSN_1856D004F:
		Engine.Console.PublicInterface.ConsoleProfileHandler ProfileData = Engine.Console.StunConsole.<ProfileData>k__BackingField

		ProfileData.Configure()
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField

		Settings.SetSettingManager(customSettingsManager) //(ISettingManager customManager)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.StunConsole
	static System.Void Write(System.String message)
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField

		UI.Write(message) //(String message)
		return
		throw new System.NullReferenceException()


