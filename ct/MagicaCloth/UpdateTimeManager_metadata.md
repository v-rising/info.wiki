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
		File Offset 0x0361DE70
		Ram Offset 0x18361f070
		Virtual Method Slot: 65535

	Method: AddFixedUpdateCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361DE60
		Ram Offset 0x18361f060
		Virtual Method Slot: 65535

	Method: get_FixedUpdateCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DBDC70
		Ram Offset 0x180dbee70
		Virtual Method Slot: 65535

	Method: GetUpdateMode:
		Accessibility: Public
		Return Type: MagicaCloth.UpdateTimeManager/UpdateMode
		File Offset 0x00C71F00
		Ram Offset 0x180c73100
		Virtual Method Slot: 65535

	Method: SetUpdateMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC630
		Ram Offset 0x180dcd830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: MagicaCloth.UpdateTimeManager/UpdateMode
			Default Value: 
	Method: get_UpdatePerSecond:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: SetUpdatePerSecond:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ucount
			Type: MagicaCloth.UpdateTimeManager/UpdateCount
			Default Value: 
	Method: get_UpdateIntervalTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0361DF20
		Ram Offset 0x18361f120
		Virtual Method Slot: 65535

	Method: get_UpdatePower:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0361DF40
		Ram Offset 0x18361f140
		Virtual Method Slot: 65535

	Method: get_TimeScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02644310
		Ram Offset 0x182645510
		Virtual Method Slot: 65535

	Method: set_TimeScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0280BA50
		Ram Offset 0x18280cc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_DeltaTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0361DEB0
		Ram Offset 0x18361f0b0
		Virtual Method Slot: 65535

	Method: get_PhysicsDeltaTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0361DEF0
		Ram Offset 0x18361f0f0
		Virtual Method Slot: 65535

	Method: get_AverageDeltaTime:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0361DEA0
		Ram Offset 0x18361f0a0
		Virtual Method Slot: 65535

	Method: get_IsUnscaledUpdate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0361DED0
		Ram Offset 0x18361f0d0
		Virtual Method Slot: 65535

	Method: get_IsDelay:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0361DEC0
		Ram Offset 0x18361f0c0
		Virtual Method Slot: 65535

	Method: get_FuturePredictionRate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x028E73C0
		Ram Offset 0x1828e85c0
		Virtual Method Slot: 65535

	Method: set_FuturePredictionRate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361DF70
		Ram Offset 0x18361f170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_UpdateBoneScale:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C81A50
		Ram Offset 0x180c82c50
		Virtual Method Slot: 65535

	Method: set_UpdateBoneScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A70
		Ram Offset 0x180c82c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_WorkerMaximumCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0361DF60
		Ram Offset 0x18361f160
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361DE80
		Ram Offset 0x18361f080
		Virtual Method Slot: 65535
