Type: Stunlock.Fmod.StudioManager:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Stunlock.Fmod.StudioManager/LoadedBank
		Stunlock.Fmod.StudioManager/GuidComparer
		Stunlock.Fmod.StudioManager/UpdateStudioSystemJob

	Static Field: cachedStudioSystemHandle
		Type: System.Int64
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: AudioRecordingDSP
		Type: FMOD.DSP
		Offset in Defining Type: 0x8
		Has Default: False

	Field: studioSystem
		Type: FMOD.Studio.System
		Offset in Defining Type: 0x10
		Has Default: False

	Field: coreSystem
		Type: FMOD.System
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <FmodPlatform>k__BackingField
		Type: Stunlock.Fmod.FMODPlatform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RenderNextAudioFrame
		Type: System.Func`1<System.Boolean>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: loadedBanks
		Type: System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: cachedDescriptions
		Type: System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_StudioSystem:
		Accessibility: Public
		Return Type: FMOD.Studio.System
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: get_CoreSystem:
		Accessibility: Public
		Return Type: FMOD.System
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_FmodPlatform:
		Accessibility: Public
		Return Type: Stunlock.Fmod.FMODPlatform
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_FmodPlatform:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: DEBUG_CALLBACK:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015E52D0
		Ram Offset 0x1815e5ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flags
			Type: FMOD.DEBUG_FLAGS
			Default Value: 
		Parameter 1:
			Name: filePtr
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: line
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: funcPtr
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: messagePtr
			Type: System.IntPtr
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015E56D0
		Ram Offset 0x1815e62d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fmodSettings
			Type: Stunlock.Fmod.Settings
			Default Value: 
		Parameter 1:
			Name: speakerMode
			Type: FMOD.SPEAKERMODE
			Default Value: 
		Parameter 2:
			Name: synchronousUpdate
			Type: System.Boolean
			Default Value: 
	Method: LoadBanks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015E6290
		Ram Offset 0x1815e6e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fmodSettings
			Type: Stunlock.Fmod.Settings
			Default Value: 
	Method: WaitForAllLoads:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015E7010
		Ram Offset 0x1815e7c10
		Virtual Method Slot: 65535

	Method: LoadBank:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015E5FE0
		Ram Offset 0x1815e6be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bankName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: loadSamples
			Type: System.Boolean
			Default Value: False
	Method: LoadedBankRegister:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x015E6860
		Ram Offset 0x1815e7460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadedBank
			Type: Stunlock.Fmod.StudioManager/LoadedBank
			Default Value: 
		Parameter 1:
			Name: bankPath
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: bankName
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: loadSamples
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: loadResult
			Type: FMOD.RESULT
			Default Value: 
	Method: UnloadBank:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015E6DE0
		Ram Offset 0x1815e79e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bankName
			Type: System.String
			Default Value: 
	Method: LoadPlugins:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x015E6660
		Ram Offset 0x1815e7260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fmodSettings
			Type: Stunlock.Fmod.Settings
			Default Value: 
	Method: SetThreadAffinity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: CheckInitResult:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x015E51C0
		Ram Offset 0x1815e5dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: FMOD.RESULT
			Default Value: 
		Parameter 1:
			Name: cause
			Type: System.String
			Default Value: 
	Method: get_IsInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015E7110
		Ram Offset 0x1815e7d10
		Virtual Method Slot: 65535

	Method: HasBankLoaded:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015E5670
		Ram Offset 0x1815e6270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadedBank
			Type: System.String
			Default Value: 
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015E5450
		Ram Offset 0x1815e6050
		Virtual Method Slot: 65535

	Method: PathToGUID:
		Accessibility: Public
		Return Type: System.Guid
		File Offset 0x015E6A30
		Ram Offset 0x1815e7630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: GetEventDescription:
		Accessibility: Public
		Return Type: FMOD.Studio.EventDescription
		File Offset 0x015E54D0
		Ram Offset 0x1815e60d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: TryCreateInstance:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015E6B70
		Ram Offset 0x1815e7770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: instance
			Type: FMOD.Studio.EventInstance
			Default Value: 
	Method: MuteAllEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x015E6950
		Ram Offset 0x1815e7550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: muted
			Type: System.Boolean
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015E6FA0
		Ram Offset 0x1815e7ba0
		Virtual Method Slot: 65535

	Method: UpdateAsync:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x015E6ED0
		Ram Offset 0x1815e7ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddAudioRecordingDSP:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015E4530
		Ram Offset 0x1815e5130
		Virtual Method Slot: 65535

	Method: SetAudioRecordingByPass:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015E6B20
		Ram Offset 0x1815e7720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015E7020
		Ram Offset 0x1815e7c20
		Virtual Method Slot: 65535
