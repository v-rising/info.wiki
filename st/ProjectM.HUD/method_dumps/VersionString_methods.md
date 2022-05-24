Type: VersionString


	Generated Pseudocode:

	Declaring Type: VersionString
	System.Void Start()
		ulong local1 = 0

		GameVersionData versionData = GameVersionUtils.GetVersionData()
		TMPro.TMP_Text text = this.Text

		UnityEngine.GameObject gameObject = text.gameObject
		System.Boolean hasData = versionData.HasData

		StunShared.UI.UIHelper.SetActive(gameObject, hasData) //(GameObject gameObject, Boolean isActive)

		if (versionData.HasData != False)
		    VersionStringVariant versionStringVariant = this.VersionStringVariant
		    TMPro.TMP_Text text2 = this.Text

		    if (versionStringVariant == 0)
                goto INSN_1805DA3FD
            endif

		    if (versionStringVariant == 0)
                goto INSN_1805DA3D9
            endif

		    if (versionStringVariant == 0)
                goto INSN_1805DA3B5
            endif

		    if (versionStringVariant == 1)
                goto INSN_1805DA3D9
            endif
		    System.String versionString = versionData.VersionString

		    text2.text = versionString
		endif
        
		return

		INSN_1805DA3B5:

		System.Int32 fullChars = gameObject.GetFullChars()
		return

		INSN_1805DA3D9:

		System.Int32 fullChars2 = gameObject.GetFullChars()
		return

		INSN_1805DA3FD:

		System.Int32 fullChars3 = gameObject.GetFullChars()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VersionString
	System.Void OnClick()

		System.Boolean keyInt = UnityEngine.Input.GetKeyInt(306) //(KeyCode key)

		if (keyInt != False)
		    ulong local3 = 0

		    System.String consoleLogPath = UnityEngine.Application.consoleLogPath

		    System.String directoryName = System.IO.Path.GetDirectoryName(consoleLogPath) //(String path)

		    UnityEngine.Application.OpenURL(directoryName) //(String url)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VersionString
	System.Void .ctor()

		base..ctor()
		return


