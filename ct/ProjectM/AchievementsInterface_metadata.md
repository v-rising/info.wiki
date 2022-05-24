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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddNotifyAchievementsUnlocked:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x022E45E0
		Ram Offset 0x1822e57e0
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
		File Offset 0x022E4480
		Ram Offset 0x1822e5680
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
		File Offset 0x022E4740
		Ram Offset 0x1822e5940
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
		File Offset 0x022E4840
		Ram Offset 0x1822e5a40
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
		File Offset 0x022E4940
		Ram Offset 0x1822e5b40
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
		File Offset 0x022E4A40
		Ram Offset 0x1822e5c40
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
		File Offset 0x022E4B40
		Ram Offset 0x1822e5d40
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
		File Offset 0x022E4C40
		Ram Offset 0x1822e5e40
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
		File Offset 0x022E4D40
		Ram Offset 0x1822e5f40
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
		File Offset 0x022E4E40
		Ram Offset 0x1822e6040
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
		File Offset 0x022E4F40
		Ram Offset 0x1822e6140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.GetAchievementDefinitionCountOptions
			Default Value: 
	Method: GetPlayerAchievementCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x022E4FF0
		Ram Offset 0x1822e61f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.GetPlayerAchievementCountOptions
			Default Value: 
	Method: GetUnlockedAchievementCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x022E50A0
		Ram Offset 0x1822e62a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Achievements.GetUnlockedAchievementCountOptions
			Default Value: 
	Method: QueryDefinitions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E5470
		Ram Offset 0x1822e6670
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
		File Offset 0x022E55B0
		Ram Offset 0x1822e67b0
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
		File Offset 0x022E56F0
		Ram Offset 0x1822e68f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: UnlockAchievements:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E5760
		Ram Offset 0x1822e6960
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
		File Offset 0x022E5150
		Ram Offset 0x1822e6350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnAchievementsUnlockedCallbackV2InternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022E51F0
		Ram Offset 0x1822e63f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryDefinitionsCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022E5290
		Ram Offset 0x1822e6490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryPlayerAchievementsCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022E5330
		Ram Offset 0x1822e6530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUnlockAchievementsCompleteCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x022E53D0
		Ram Offset 0x1822e65d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 