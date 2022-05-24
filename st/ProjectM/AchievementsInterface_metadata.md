Type: Epic.OnlineServices.Achievements.AchievementsInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AchievementUnlocktimeUndefined
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: -1

	Static Field: StatthresholdsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: StatthresholdApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: QueryplayerachievementsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: QuerydefinitionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: PlayerstatinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: PlayerachievementApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: GetunlockedachievementcountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetplayerachievementcountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetachievementdefinitioncountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: Definitionv2ApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: DefinitionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyunlockedachievementbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyunlockedachievementbyachievementidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopyplayerachievementbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: CopyplayerachievementbyachievementidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: Copydefinitionv2ByindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: Copydefinitionv2ByachievementidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: CopydefinitionbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopydefinitionbyachievementidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: Copyachievementdefinitionv2ByindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: Copyachievementdefinitionv2ByachievementidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: Addnotifyachievementsunlockedv2ApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: AddnotifyachievementsunlockedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UnlockachievementsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UnlockedachievementApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddNotifyAchievementsUnlocked:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x049496B0
		Ram Offset 0x18494a2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.AddNotifyAchievementsUnlockedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallback
			Default Value: 
	Method: AddNotifyAchievementsUnlockedV2:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04949550
		Ram Offset 0x18494a150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.AddNotifyAchievementsUnlockedV2Options
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.Achievements.OnAchievementsUnlockedCallbackV2
			Default Value: 
	Method: CopyAchievementDefinitionByAchievementId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04949810
		Ram Offset 0x18494a410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.CopyAchievementDefinitionByAchievementIdOptions
			Default Value: 
		Parameter 1:
			Name: outDefinition
			Type: Epic.OnlineServices.Achievements.Definition
			Default Value: 
	Method: CopyAchievementDefinitionByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04949910
		Ram Offset 0x18494a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.CopyAchievementDefinitionByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outDefinition
			Type: Epic.OnlineServices.Achievements.Definition
			Default Value: 
	Method: CopyAchievementDefinitionV2ByAchievementId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04949A10
		Ram Offset 0x18494a610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.CopyAchievementDefinitionV2ByAchievementIdOptions
			Default Value: 
		Parameter 1:
			Name: outDefinition
			Type: Epic.OnlineServices.Achievements.DefinitionV2
			Default Value: 
	Method: CopyAchievementDefinitionV2ByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04949B10
		Ram Offset 0x18494a710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.CopyAchievementDefinitionV2ByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outDefinition
			Type: Epic.OnlineServices.Achievements.DefinitionV2
			Default Value: 
	Method: CopyPlayerAchievementByAchievementId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04949C10
		Ram Offset 0x18494a810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.CopyPlayerAchievementByAchievementIdOptions
			Default Value: 
		Parameter 1:
			Name: outAchievement
			Type: Epic.OnlineServices.Achievements.PlayerAchievement
			Default Value: 
	Method: CopyPlayerAchievementByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04949D10
		Ram Offset 0x18494a910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.CopyPlayerAchievementByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outAchievement
			Type: Epic.OnlineServices.Achievements.PlayerAchievement
			Default Value: 
	Method: CopyUnlockedAchievementByAchievementId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04949E10
		Ram Offset 0x18494aa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.CopyUnlockedAchievementByAchievementIdOptions
			Default Value: 
		Parameter 1:
			Name: outAchievement
			Type: Epic.OnlineServices.Achievements.UnlockedAchievement
			Default Value: 
	Method: CopyUnlockedAchievementByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x04949F10
		Ram Offset 0x18494ab10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.CopyUnlockedAchievementByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outAchievement
			Type: Epic.OnlineServices.Achievements.UnlockedAchievement
			Default Value: 
	Method: GetAchievementDefinitionCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0494A010
		Ram Offset 0x18494ac10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.GetAchievementDefinitionCountOptions
			Default Value: 
	Method: GetPlayerAchievementCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0494A0C0
		Ram Offset 0x18494acc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.GetPlayerAchievementCountOptions
			Default Value: 
	Method: GetUnlockedAchievementCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0494A170
		Ram Offset 0x18494ad70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.GetUnlockedAchievementCountOptions
			Default Value: 
	Method: QueryDefinitions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494A540
		Ram Offset 0x18494b140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.QueryDefinitionsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Achievements.OnQueryDefinitionsCompleteCallback
			Default Value: 
	Method: QueryPlayerAchievements:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494A680
		Ram Offset 0x18494b280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.QueryPlayerAchievementsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Achievements.OnQueryPlayerAchievementsCompleteCallback
			Default Value: 
	Method: RemoveNotifyAchievementsUnlocked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494A7C0
		Ram Offset 0x18494b3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: UnlockAchievements:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0494A830
		Ram Offset 0x18494b430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.UnlockAchievementsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Achievements.OnUnlockAchievementsCompleteCallback
			Default Value: 
	Method: OnAchievementsUnlockedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0494A220
		Ram Offset 0x18494ae20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnAchievementsUnlockedCallbackV2InternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0494A2C0
		Ram Offset 0x18494aec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryDefinitionsCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0494A360
		Ram Offset 0x18494af60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryPlayerAchievementsCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0494A400
		Ram Offset 0x18494b000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUnlockAchievementsCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0494A4A0
		Ram Offset 0x18494b0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 