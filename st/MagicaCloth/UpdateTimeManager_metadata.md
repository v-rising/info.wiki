Type: MagicaCloth.UpdateTimeManager:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		MagicaCloth.UpdateTimeManager/UpdateCount
		MagicaCloth.UpdateTimeManager/UpdateMode

	Field: updatePerSeccond
		Type: MagicaCloth.UpdateTimeManager/UpdateCount
		Offset in Defining Type: 0x10
		Has Default: False

	Field: updateMode
		Type: MagicaCloth.UpdateTimeManager/UpdateMode
		Offset in Defining Type: 0x14
		Has Default: False

	Field: timeScale
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: futurePredictionRate
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: updateBoneScale
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: fixedUpdateCount
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Method: ResetFixedUpdateCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8D570
		Ram Offset 0x181a8e170
		Virtual Method Slot: 65535

	Method: AddFixedUpdateCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8D560
		Ram Offset 0x181a8e160
		Virtual Method Slot: 65535

	Method: get_FixedUpdateCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x012E6010
		Ram Offset 0x1812e6c10
		Virtual Method Slot: 65535

	Method: GetUpdateMode:
		Accessibility: Public
		Return Type: MagicaCloth.UpdateTimeManager/UpdateMode
		File Offset 0x0022CC70
		Ram Offset 0x18022d870
		Virtual Method Slot: 65535

	Method: SetUpdateMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DE1AF0
		Ram Offset 0x180de26f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: MagicaCloth.UpdateTimeManager/UpdateMode
			Default Value: 
	Method: get_UpdatePerSecond:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: SetUpdatePerSecond:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ucount
			Type: MagicaCloth.UpdateTimeManager/UpdateCount
			Default Value: 
	Method: get_UpdateIntervalTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A8D620
		Ram Offset 0x181a8e220
		Virtual Method Slot: 65535

	Method: get_UpdatePower:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A8D640
		Ram Offset 0x181a8e240
		Virtual Method Slot: 65535

	Method: get_TimeScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00E0A1E0
		Ram Offset 0x180e0ade0
		Virtual Method Slot: 65535

	Method: set_TimeScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01011B60
		Ram Offset 0x181012760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_DeltaTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A8D5B0
		Ram Offset 0x181a8e1b0
		Virtual Method Slot: 65535

	Method: get_PhysicsDeltaTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A8D5F0
		Ram Offset 0x181a8e1f0
		Virtual Method Slot: 65535

	Method: get_AverageDeltaTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A8D5A0
		Ram Offset 0x181a8e1a0
		Virtual Method Slot: 65535

	Method: get_IsUnscaledUpdate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A8D5D0
		Ram Offset 0x181a8e1d0
		Virtual Method Slot: 65535

	Method: get_IsDelay:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A8D5C0
		Ram Offset 0x181a8e1c0
		Virtual Method Slot: 65535

	Method: get_FuturePredictionRate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A05FE0
		Ram Offset 0x181a06be0
		Virtual Method Slot: 65535

	Method: set_FuturePredictionRate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8D670
		Ram Offset 0x181a8e270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_UpdateBoneScale:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB6D80
		Ram Offset 0x180db7980
		Virtual Method Slot: 65535

	Method: set_UpdateBoneScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DB6E10
		Ram Offset 0x180db7a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_WorkerMaximumCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A8D660
		Ram Offset 0x181a8e260
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8D580
		Ram Offset 0x181a8e180
		Virtual Method Slot: 65535
