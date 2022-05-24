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
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: get_CoreSystem:
		Accessibility: Public
		Return Type: FMOD.System
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_FmodPlatform:
		Accessibility: Public
		Return Type: Stunlock.Fmod.FMODPlatform
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_FmodPlatform:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Stunlock.Fmod.FMODPlatform
			Default Value: 
	Method: DEBUG_CALLBACK:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x030001F0
		Ram Offset 0x1830013f0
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
		File Offset 0x030005F0
		Ram Offset 0x1830017f0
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
		File Offset 0x030011B0
		Ram Offset 0x1830023b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fmodSettings
			Type: Stunlock.Fmod.Settings
			Default Value: 
	Method: WaitForAllLoads:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03001F30
		Ram Offset 0x183003130
		Virtual Method Slot: 65535

	Method: LoadBank:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03000F00
		Ram Offset 0x183002100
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
		File Offset 0x03001780
		Ram Offset 0x183002980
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
		File Offset 0x03001D00
		Ram Offset 0x183002f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bankName
			Type: System.String
			Default Value: 
	Method: LoadPlugins:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03001580
		Ram Offset 0x183002780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fmodSettings
			Type: Stunlock.Fmod.Settings
			Default Value: 
	Method: SetThreadAffinity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: CheckInitResult:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030000E0
		Ram Offset 0x1830012e0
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
		File Offset 0x03002030
		Ram Offset 0x183003230
		Virtual Method Slot: 65535

	Method: HasBankLoaded:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03000590
		Ram Offset 0x183001790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadedBank
			Type: System.String
			Default Value: 
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03000370
		Ram Offset 0x183001570
		Virtual Method Slot: 65535

	Method: PathToGUID:
		Accessibility: Public
		Return Type: System.Guid
		File Offset 0x03001950
		Ram Offset 0x183002b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: GetEventDescription:
		Accessibility: Public
		Return Type: FMOD.Studio.EventDescription
		File Offset 0x030003F0
		Ram Offset 0x1830015f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: System.Guid
			Default Value: 
	Method: TryCreateInstance:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03001A90
		Ram Offset 0x183002c90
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
		File Offset 0x03001870
		Ram Offset 0x183002a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: muted
			Type: System.Boolean
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03001EC0
		Ram Offset 0x1830030c0
		Virtual Method Slot: 65535

	Method: UpdateAsync:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03001DF0
		Ram Offset 0x183002ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddAudioRecordingDSP:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FFF450
		Ram Offset 0x183000650
		Virtual Method Slot: 65535

	Method: SetAudioRecordingByPass:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03001A40
		Ram Offset 0x183002c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03001F40
		Ram Offset 0x183003140
		Virtual Method Slot: 65535
