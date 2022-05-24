Type: FMOD.Studio.System:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: create:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8A270
		Ram Offset 0x185e8b470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: FMOD.Studio.System
			Default Value: 
	Method: setAdvancedSettings:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8CDC0
		Ram Offset 0x185e8dfc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: FMOD.Studio.ADVANCEDSETTINGS
			Default Value: 
	Method: setAdvancedSettings:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8CC50
		Ram Offset 0x185e8de50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: FMOD.Studio.ADVANCEDSETTINGS
			Default Value: 
		Parameter 1:
			Name: encryptionKey
			Type: System.String
			Default Value: 
	Method: getAdvancedSettings:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8A3F0
		Ram Offset 0x185e8b5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: FMOD.Studio.ADVANCEDSETTINGS
			Default Value: 
	Method: initialize:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8BF70
		Ram Offset 0x185e8d170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxchannels
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: studioflags
			Type: FMOD.Studio.INITFLAGS
			Default Value: 
		Parameter 2:
			Name: flags
			Type: FMOD.INITFLAGS
			Default Value: 
		Parameter 3:
			Name: extradriverdata
			Type: System.IntPtr
			Default Value: 
	Method: release:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8CB50
		Ram Offset 0x185e8dd50
		Virtual Method Slot: 65535

	Method: update:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D850
		Ram Offset 0x185e8ea50
		Virtual Method Slot: 65535

	Method: getCoreSystem:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8ACA0
		Ram Offset 0x185e8bea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coresystem
			Type: FMOD.System
			Default Value: 
	Method: getEvent:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8ADD0
		Ram Offset 0x185e8bfd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: _event
			Type: FMOD.Studio.EventDescription
			Default Value: 
	Method: getBus:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8AA90
		Ram Offset 0x185e8bc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: bus
			Type: FMOD.Studio.Bus
			Default Value: 
	Method: getVCA:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8BDB0
		Ram Offset 0x185e8cfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: vca
			Type: FMOD.Studio.VCA
			Default Value: 
	Method: getBank:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8A7E0
		Ram Offset 0x185e8b9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: bank
			Type: FMOD.Studio.Bank
			Default Value: 
	Method: getEventByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8AD30
		Ram Offset 0x185e8bf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: _event
			Type: FMOD.Studio.EventDescription
			Default Value: 
	Method: getBusByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8A9F0
		Ram Offset 0x185e8bbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: bus
			Type: FMOD.Studio.Bus
			Default Value: 
	Method: getVCAByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8BD10
		Ram Offset 0x185e8cf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: vca
			Type: FMOD.Studio.VCA
			Default Value: 
	Method: getBankByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8A520
		Ram Offset 0x185e8b720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: bank
			Type: FMOD.Studio.Bank
			Default Value: 
	Method: getSoundInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8BA00
		Ram Offset 0x185e8cc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: info
			Type: FMOD.Studio.SOUND_INFO
			Default Value: 
	Method: getParameterDescriptionByName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B630
		Ram Offset 0x185e8c830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: parameter
			Type: FMOD.Studio.PARAMETER_DESCRIPTION
			Default Value: 
	Method: getParameterDescriptionByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B590
		Ram Offset 0x185e8c790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 1:
			Name: parameter
			Type: FMOD.Studio.PARAMETER_DESCRIPTION
			Default Value: 
	Method: getParameterByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B320
		Ram Offset 0x185e8c520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: getParameterByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B270
		Ram Offset 0x185e8c470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: finalvalue
			Type: System.Single
			Default Value: 
	Method: setParameterByID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D220
		Ram Offset 0x185e8e420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: False
	Method: setParametersByIDs:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D470
		Ram Offset 0x185e8e670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ids
			Type: FMOD.Studio.PARAMETER_ID[]
			Default Value: 
		Parameter 1:
			Name: values
			Type: System.Single[]
			Default Value: 
		Parameter 2:
			Name: count
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: False
	Method: getParameterByName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B560
		Ram Offset 0x185e8c760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: getParameterByName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B3D0
		Ram Offset 0x185e8c5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: finalvalue
			Type: System.Single
			Default Value: 
	Method: setParameterByName:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D2D0
		Ram Offset 0x185e8e4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: False
	Method: lookupID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8C700
		Ram Offset 0x185e8d900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: lookupPath:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8C880
		Ram Offset 0x185e8da80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 1:
			Name: path
			Type: System.String
			Default Value: 
	Method: getNumListeners:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B1E0
		Ram Offset 0x185e8c3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numlisteners
			Type: System.Int32
			Default Value: 
	Method: setNumListeners:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D190
		Ram Offset 0x185e8e390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numlisteners
			Type: System.Int32
			Default Value: 
	Method: getListenerAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8AFF0
		Ram Offset 0x185e8c1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
	Method: getListenerAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8AF50
		Ram Offset 0x185e8c150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
		Parameter 2:
			Name: attenuationposition
			Type: FMOD.VECTOR
			Default Value: 
	Method: setListenerAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8CF90
		Ram Offset 0x185e8e190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
	Method: setListenerAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D050
		Ram Offset 0x185e8e250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
		Parameter 2:
			Name: attenuationposition
			Type: FMOD.VECTOR
			Default Value: 
	Method: getListenerWeight:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B0B0
		Ram Offset 0x185e8c2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: setListenerWeight:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D0F0
		Ram Offset 0x185e8e2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: loadBankFile:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8C2D0
		Ram Offset 0x185e8d4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filename
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: flags
			Type: FMOD.Studio.LOAD_BANK_FLAGS
			Default Value: 
		Parameter 2:
			Name: bank
			Type: FMOD.Studio.Bank
			Default Value: 
	Method: loadBankMemory:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8C460
		Ram Offset 0x185e8d660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: flags
			Type: FMOD.Studio.LOAD_BANK_FLAGS
			Default Value: 
		Parameter 2:
			Name: bank
			Type: FMOD.Studio.Bank
			Default Value: 
	Method: loadBankCustom:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8C0E0
		Ram Offset 0x185e8d2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: info
			Type: FMOD.Studio.BANK_INFO
			Default Value: 
		Parameter 1:
			Name: flags
			Type: FMOD.Studio.LOAD_BANK_FLAGS
			Default Value: 
		Parameter 2:
			Name: bank
			Type: FMOD.Studio.Bank
			Default Value: 
	Method: unloadAll:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D7D0
		Ram Offset 0x185e8e9d0
		Virtual Method Slot: 65535

	Method: flushCommands:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8A2F0
		Ram Offset 0x185e8b4f0
		Virtual Method Slot: 65535

	Method: flushSampleLoading:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8A370
		Ram Offset 0x185e8b570
		Virtual Method Slot: 65535

	Method: startCommandCapture:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D5D0
		Ram Offset 0x185e8e7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filename
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: flags
			Type: FMOD.Studio.COMMANDCAPTURE_FLAGS
			Default Value: 
	Method: stopCommandCapture:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D750
		Ram Offset 0x185e8e950
		Virtual Method Slot: 65535

	Method: loadCommandReplay:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8C570
		Ram Offset 0x185e8d770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filename
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: flags
			Type: FMOD.Studio.COMMANDREPLAY_FLAGS
			Default Value: 
		Parameter 2:
			Name: replay
			Type: FMOD.Studio.CommandReplay
			Default Value: 
	Method: getBankCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8A5C0
		Ram Offset 0x185e8b7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getBankList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8A5D0
		Ram Offset 0x185e8b7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.Bank[]
			Default Value: 
	Method: getParameterDescriptionCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B7B0
		Ram Offset 0x185e8c9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getParameterDescriptionList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B7C0
		Ram Offset 0x185e8c9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.PARAMETER_DESCRIPTION[]
			Default Value: 
	Method: getCPUUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8AC10
		Ram Offset 0x185e8be10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: usage
			Type: FMOD.Studio.CPU_USAGE
			Default Value: 
	Method: getBufferUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8A960
		Ram Offset 0x185e8bb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: usage
			Type: FMOD.Studio.BUFFER_USAGE
			Default Value: 
	Method: resetBufferUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8CBD0
		Ram Offset 0x185e8ddd0
		Virtual Method Slot: 65535

	Method: setCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8CEF0
		Ram Offset 0x185e8e0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callback
			Type: FMOD.Studio.SYSTEM_CALLBACK
			Default Value: 
		Parameter 1:
			Name: callbackmask
			Type: FMOD.Studio.SYSTEM_CALLBACK_TYPE
			Default Value: 4294967295
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8BC80
		Ram Offset 0x185e8ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8D540
		Ram Offset 0x185e8e740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getMemoryUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8B150
		Ram Offset 0x185e8c350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: memoryusage
			Type: FMOD.Studio.MEMORY_USAGE
			Default Value: 
	Method: FMOD_Studio_System_Create:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E87E40
		Ram Offset 0x185e89040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: headerversion
			Type: System.UInt32
			Default Value: 
	Method: FMOD_Studio_System_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05E89310
		Ram Offset 0x185e8a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_SetAdvancedSettings:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89990
		Ram Offset 0x185e8ab90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: settings
			Type: FMOD.Studio.ADVANCEDSETTINGS
			Default Value: 
	Method: FMOD_Studio_System_GetAdvancedSettings:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E87FD0
		Ram Offset 0x185e891d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: settings
			Type: FMOD.Studio.ADVANCEDSETTINGS
			Default Value: 
	Method: FMOD_Studio_System_Initialize:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89260
		Ram Offset 0x185e8a460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: maxchannels
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: studioflags
			Type: FMOD.Studio.INITFLAGS
			Default Value: 
		Parameter 3:
			Name: flags
			Type: FMOD.INITFLAGS
			Default Value: 
		Parameter 4:
			Name: extradriverdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89890
		Ram Offset 0x185e8aa90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_Update:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E8A1B0
		Ram Offset 0x185e8b3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetCoreSystem:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88570
		Ram Offset 0x185e89770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: coresystem
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetEvent:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E886A0
		Ram Offset 0x185e898a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: path
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: _event
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetBus:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88430
		Ram Offset 0x185e89630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: path
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: bus
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetVCA:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E891B0
		Ram Offset 0x185e8a3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: path
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: vca
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetBank:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88250
		Ram Offset 0x185e89450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: path
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetEventByID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88600
		Ram Offset 0x185e89800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 2:
			Name: _event
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetBusByID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88390
		Ram Offset 0x185e89590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 2:
			Name: bus
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetVCAByID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89110
		Ram Offset 0x185e8a310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 2:
			Name: vca
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetBankByID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88060
		Ram Offset 0x185e89260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 2:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetSoundInfo:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88ED0
		Ram Offset 0x185e8a0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: key
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: info
			Type: FMOD.Studio.SOUND_INFO
			Default Value: 
	Method: FMOD_Studio_System_GetParameterDescriptionByName:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88C60
		Ram Offset 0x185e89e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: parameter
			Type: FMOD.Studio.PARAMETER_DESCRIPTION
			Default Value: 
	Method: FMOD_Studio_System_GetParameterDescriptionByID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88BC0
		Ram Offset 0x185e89dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 2:
			Name: parameter
			Type: FMOD.Studio.PARAMETER_DESCRIPTION
			Default Value: 
	Method: FMOD_Studio_System_GetParameterByID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88A50
		Ram Offset 0x185e89c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: finalvalue
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_System_SetParameterByID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89D30
		Ram Offset 0x185e8af30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: FMOD.Studio.PARAMETER_ID
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_System_SetParametersByIDs:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89EA0
		Ram Offset 0x185e8b0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: ids
			Type: FMOD.Studio.PARAMETER_ID[]
			Default Value: 
		Parameter 2:
			Name: values
			Type: System.Single[]
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_System_GetParameterByName:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88B00
		Ram Offset 0x185e89d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: finalvalue
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_System_SetParameterByName:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89DE0
		Ram Offset 0x185e8afe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: ignoreseekspeed
			Type: System.Boolean
			Default Value: 
	Method: FMOD_Studio_System_LookupID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89720
		Ram Offset 0x185e8a920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: path
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: FMOD_Studio_System_LookupPath:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E897D0
		Ram Offset 0x185e8a9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 2:
			Name: path
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: size
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: retrieved
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_System_GetNumListeners:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E889C0
		Ram Offset 0x185e89bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numlisteners
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_System_SetNumListeners:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89CA0
		Ram Offset 0x185e8aea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numlisteners
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_System_GetListenerAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E887F0
		Ram Offset 0x185e899f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
		Parameter 3:
			Name: zero
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetListenerAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88750
		Ram Offset 0x185e89950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
		Parameter 3:
			Name: attenuationposition
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD_Studio_System_SetListenerAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89AC0
		Ram Offset 0x185e8acc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
		Parameter 3:
			Name: zero
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_SetListenerAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89B60
		Ram Offset 0x185e8ad60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: attributes
			Type: FMOD.ATTRIBUTES_3D
			Default Value: 
		Parameter 3:
			Name: attenuationposition
			Type: FMOD.VECTOR
			Default Value: 
	Method: FMOD_Studio_System_GetListenerWeight:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88890
		Ram Offset 0x185e89a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_System_SetListenerWeight:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89C00
		Ram Offset 0x185e8ae00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: listener
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_System_LoadBankFile:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E894E0
		Ram Offset 0x185e8a6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: filename
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: flags
			Type: FMOD.Studio.LOAD_BANK_FLAGS
			Default Value: 
		Parameter 3:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_LoadBankMemory:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E895A0
		Ram Offset 0x185e8a7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: buffer
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: mode
			Type: FMOD.Studio.LOAD_MEMORY_MODE
			Default Value: 
		Parameter 4:
			Name: flags
			Type: FMOD.Studio.LOAD_BANK_FLAGS
			Default Value: 
		Parameter 5:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_LoadBankCustom:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89390
		Ram Offset 0x185e8a590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: info
			Type: FMOD.Studio.BANK_INFO
			Default Value: 
		Parameter 2:
			Name: flags
			Type: FMOD.Studio.LOAD_BANK_FLAGS
			Default Value: 
		Parameter 3:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_UnloadAll:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E8A130
		Ram Offset 0x185e8b330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_FlushCommands:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E87ED0
		Ram Offset 0x185e890d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_FlushSampleLoading:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E87F50
		Ram Offset 0x185e89150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_StartCommandCapture:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E8A000
		Ram Offset 0x185e8b200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: filename
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: flags
			Type: FMOD.Studio.COMMANDCAPTURE_FLAGS
			Default Value: 
	Method: FMOD_Studio_System_StopCommandCapture:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E8A0B0
		Ram Offset 0x185e8b2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_LoadCommandReplay:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89660
		Ram Offset 0x185e8a860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: filename
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: flags
			Type: FMOD.Studio.COMMANDREPLAY_FLAGS
			Default Value: 
		Parameter 3:
			Name: replay
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetBankCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88100
		Ram Offset 0x185e89300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_System_GetBankList:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88190
		Ram Offset 0x185e89390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: array
			Type: System.IntPtr[]
			Default Value: 
		Parameter 2:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_System_GetParameterDescriptionCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88D10
		Ram Offset 0x185e89f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_System_GetParameterDescriptionList:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88DA0
		Ram Offset 0x185e89fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: array
			Type: FMOD.Studio.PARAMETER_DESCRIPTION[]
			Default Value: 
		Parameter 2:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_System_GetCPUUsage:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E884E0
		Ram Offset 0x185e896e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: usage
			Type: FMOD.Studio.CPU_USAGE
			Default Value: 
	Method: FMOD_Studio_System_GetBufferUsage:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88300
		Ram Offset 0x185e89500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: usage
			Type: FMOD.Studio.BUFFER_USAGE
			Default Value: 
	Method: FMOD_Studio_System_ResetBufferUsage:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89910
		Ram Offset 0x185e8ab10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_SetCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89A20
		Ram Offset 0x185e8ac20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callback
			Type: FMOD.Studio.SYSTEM_CALLBACK
			Default Value: 
		Parameter 2:
			Name: callbackmask
			Type: FMOD.Studio.SYSTEM_CALLBACK_TYPE
			Default Value: 
	Method: FMOD_Studio_System_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89080
		Ram Offset 0x185e8a280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E89F70
		Ram Offset 0x185e8b170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetMemoryUsage:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E88930
		Ram Offset 0x185e89b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: memoryusage
			Type: FMOD.Studio.MEMORY_USAGE
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC4850
		Ram Offset 0x180cc5a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.IntPtr
			Default Value: 
	Method: hasHandle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E8BF30
		Ram Offset 0x185e8d130
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E8A230
		Ram Offset 0x185e8b430
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E8C020
		Ram Offset 0x185e8d220
		Virtual Method Slot: 65535
