Type: DebugLogsView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugLogsView
	System.Void Update()
		ProjectM.LogCatcher/LogData _Data = ProjectM.LogCatcher._Data
		Unity.Entities.World _ClientWorld = this._ClientWorld

		if (_ClientWorld != 0)

		    System.Boolean isCreated = _ClientWorld.IsCreated

		    if (isCreated != False)
                goto INSN_182D99974
            endif
		endif
        

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)
		this._ClientWorld = world

		INSN_182D99974:
		Unity.Entities.World _ClientWorld2 = this._ClientWorld

		if (_ClientWorld2 == 0)
            goto INSN_182D999B7
        endif

		ProjectM.UI.DebugLogsViewSystem existingSystem = _ClientWorld2.GetExistingSystem<ProjectM.UI.DebugLogsViewSystem>()
		ProjectM.ServerDebugLogs serverDebugLogs = existingSystem.ServerDebugLogs

		INSN_182D999B7:
		ulong local10 = 0
		ulong local11 = 0
		TMPro.TMP_Text logsText = this.LogsText

		System.String string = .GetString()

		logsText.text = string
		TMPro.TMP_Text warningsText = this.WarningsText
		System.Int32 local15 = _Data.LogCount

		System.String string2 = .GetString("{0} ({1})", local15, local10) //(String formatString, Int32 val1, Int32 val2)

		warningsText.text = string2
		TMPro.TMP_Text errorsText = this.ErrorsText

		System.String string3 = .GetString()

		errorsText.text = string3
		TMPro.TMP_Text exceptionsText = this.ExceptionsText

		System.String string4 = .GetString()

		exceptionsText.text = string4
		TMPro.TMP_Text logsText2 = this.LogsText

		UnityEngine.GameObject gameObject = logsText2.gameObject

		if ( <= 0)
            goto INSN_182D99B2F
        endif

		INSN_182D99B2F:
		ulong local26 = 0
		System.Boolean local27 =  > local26

		StunShared.UI.UIHelper.SetActive(gameObject, local27) //(GameObject gameObject, Boolean isActive)
		TMPro.TMP_Text warningsText2 = this.WarningsText

		UnityEngine.GameObject gameObject2 = warningsText2.gameObject

		if (_Data <= 0)
            goto INSN_182D99B63
        endif

		INSN_182D99B63:
		System.Boolean local33 = local10 > 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local33) //(GameObject gameObject, Boolean isActive)
		TMPro.TMP_Text errorsText2 = this.ErrorsText

		UnityEngine.GameObject gameObject3 = errorsText2.gameObject

		if ( <= 0)
            goto INSN_182D99B93
        endif

		INSN_182D99B93:
		System.Boolean local39 = local10 > 0

		StunShared.UI.UIHelper.SetActive(gameObject3, local39) //(GameObject gameObject, Boolean isActive)
		TMPro.TMP_Text exceptionsText2 = this.ExceptionsText

		UnityEngine.GameObject gameObject4 = exceptionsText2.gameObject
		ulong local44 = 0
		System.Boolean local45 =  > local44

		StunShared.UI.UIHelper.SetActive(gameObject4, local45) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugLogsView
	ProjectM.ServerDebugLogs GetServerLogs()

		if ("Client_0" != 0)

		    [instruction error - managed method being called is null]

		    if ("Client_0" != 0)
                goto INSN_182D99806
            endif
		endif
        

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)
		il2cppMethodInfo. = world

		INSN_182D99806:

		if ("Client_0" == 0)
            goto INSN_182D99838
        endif

		ProjectM.UI.DebugLogsViewSystem existingSystem = .GetExistingSystem<ProjectM.UI.DebugLogsViewSystem>()
		ProjectM.ServerDebugLogs serverDebugLogs = existingSystem.ServerDebugLogs
		this. = serverDebugLogs
		return this

		INSN_182D99838:
		ulong local6 = 0
		return constant12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugLogsView
	System.Void .ctor()

		base..ctor()
		return


