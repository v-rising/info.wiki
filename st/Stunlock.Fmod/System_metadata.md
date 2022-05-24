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
		File Offset 0x04564E20
		Ram Offset 0x184565a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: FMOD.Studio.System
			Default Value: 
	Method: setAdvancedSettings:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04567970
		Ram Offset 0x184568570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: FMOD.Studio.ADVANCEDSETTINGS
			Default Value: 
	Method: setAdvancedSettings:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04567800
		Ram Offset 0x184568400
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
		File Offset 0x04564FA0
		Ram Offset 0x184565ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: FMOD.Studio.ADVANCEDSETTINGS
			Default Value: 
	Method: initialize:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04566B20
		Ram Offset 0x184567720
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
		File Offset 0x04567700
		Ram Offset 0x184568300
		Virtual Method Slot: 65535

	Method: update:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04568400
		Ram Offset 0x184569000
		Virtual Method Slot: 65535

	Method: getCoreSystem:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04565850
		Ram Offset 0x184566450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coresystem
			Type: FMOD.System
			Default Value: 
	Method: getEvent:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04565980
		Ram Offset 0x184566580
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
		File Offset 0x04565640
		Ram Offset 0x184566240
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
		File Offset 0x04566960
		Ram Offset 0x184567560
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
		File Offset 0x04565390
		Ram Offset 0x184565f90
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
		File Offset 0x045658E0
		Ram Offset 0x1845664e0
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
		File Offset 0x045655A0
		Ram Offset 0x1845661a0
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
		File Offset 0x045668C0
		Ram Offset 0x1845674c0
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
		File Offset 0x045650D0
		Ram Offset 0x184565cd0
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
		File Offset 0x045665B0
		Ram Offset 0x1845671b0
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
		File Offset 0x045661E0
		Ram Offset 0x184566de0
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
		File Offset 0x04566140
		Ram Offset 0x184566d40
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
		File Offset 0x04565ED0
		Ram Offset 0x184566ad0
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
		File Offset 0x04565E20
		Ram Offset 0x184566a20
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
		File Offset 0x04567DD0
		Ram Offset 0x1845689d0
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
		File Offset 0x04568020
		Ram Offset 0x184568c20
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
		File Offset 0x04566110
		Ram Offset 0x184566d10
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
		File Offset 0x04565F80
		Ram Offset 0x184566b80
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
		File Offset 0x04567E80
		Ram Offset 0x184568a80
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
		File Offset 0x045672B0
		Ram Offset 0x184567eb0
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
		File Offset 0x04567430
		Ram Offset 0x184568030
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
		File Offset 0x04565D90
		Ram Offset 0x184566990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numlisteners
			Type: System.Int32
			Default Value: 
	Method: setNumListeners:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04567D40
		Ram Offset 0x184568940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numlisteners
			Type: System.Int32
			Default Value: 
	Method: getListenerAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04565BA0
		Ram Offset 0x1845667a0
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
		File Offset 0x04565B00
		Ram Offset 0x184566700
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
		File Offset 0x04567B40
		Ram Offset 0x184568740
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
		File Offset 0x04567C00
		Ram Offset 0x184568800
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
		File Offset 0x04565C60
		Ram Offset 0x184566860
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
		File Offset 0x04567CA0
		Ram Offset 0x1845688a0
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
		File Offset 0x04566E80
		Ram Offset 0x184567a80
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
		File Offset 0x04567010
		Ram Offset 0x184567c10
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
		File Offset 0x04566C90
		Ram Offset 0x184567890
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
		File Offset 0x04568380
		Ram Offset 0x184568f80
		Virtual Method Slot: 65535

	Method: flushCommands:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04564EA0
		Ram Offset 0x184565aa0
		Virtual Method Slot: 65535

	Method: flushSampleLoading:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04564F20
		Ram Offset 0x184565b20
		Virtual Method Slot: 65535

	Method: startCommandCapture:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04568180
		Ram Offset 0x184568d80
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
		File Offset 0x04568300
		Ram Offset 0x184568f00
		Virtual Method Slot: 65535

	Method: loadCommandReplay:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04567120
		Ram Offset 0x184567d20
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
		File Offset 0x04565170
		Ram Offset 0x184565d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getBankList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04565180
		Ram Offset 0x184565d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.Bank[]
			Default Value: 
	Method: getParameterDescriptionCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04566360
		Ram Offset 0x184566f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getParameterDescriptionList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04566370
		Ram Offset 0x184566f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.PARAMETER_DESCRIPTION[]
			Default Value: 
	Method: getCPUUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x045657C0
		Ram Offset 0x1845663c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: usage
			Type: FMOD.Studio.CPU_USAGE
			Default Value: 
	Method: getBufferUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04565510
		Ram Offset 0x184566110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: usage
			Type: FMOD.Studio.BUFFER_USAGE
			Default Value: 
	Method: resetBufferUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04567780
		Ram Offset 0x184568380
		Virtual Method Slot: 65535

	Method: setCallback:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04567AA0
		Ram Offset 0x1845686a0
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
		File Offset 0x04566830
		Ram Offset 0x184567430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x045680F0
		Ram Offset 0x184568cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getMemoryUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04565D00
		Ram Offset 0x184566900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: memoryusage
			Type: FMOD.Studio.MEMORY_USAGE
			Default Value: 
	Method: FMOD_Studio_System_Create:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x045629F0
		Ram Offset 0x1845635f0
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
		File Offset 0x04563EC0
		Ram Offset 0x184564ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_SetAdvancedSettings:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04564540
		Ram Offset 0x184565140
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
		File Offset 0x04562B80
		Ram Offset 0x184563780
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
		File Offset 0x04563E10
		Ram Offset 0x184564a10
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
		File Offset 0x04564440
		Ram Offset 0x184565040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_Update:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04564D60
		Ram Offset 0x184565960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_GetCoreSystem:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04563120
		Ram Offset 0x184563d20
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
		File Offset 0x04563250
		Ram Offset 0x184563e50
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
		File Offset 0x04562FE0
		Ram Offset 0x184563be0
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
		File Offset 0x04563D60
		Ram Offset 0x184564960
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
		File Offset 0x04562E00
		Ram Offset 0x184563a00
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
		File Offset 0x045631B0
		Ram Offset 0x184563db0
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
		File Offset 0x04562F40
		Ram Offset 0x184563b40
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
		File Offset 0x04563CC0
		Ram Offset 0x1845648c0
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
		File Offset 0x04562C10
		Ram Offset 0x184563810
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
		File Offset 0x04563A80
		Ram Offset 0x184564680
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
		File Offset 0x04563810
		Ram Offset 0x184564410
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
		File Offset 0x04563770
		Ram Offset 0x184564370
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
		File Offset 0x04563600
		Ram Offset 0x184564200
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
		File Offset 0x045648E0
		Ram Offset 0x1845654e0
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
		File Offset 0x04564A50
		Ram Offset 0x184565650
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
		File Offset 0x045636B0
		Ram Offset 0x1845642b0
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
		File Offset 0x04564990
		Ram Offset 0x184565590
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
		File Offset 0x045642D0
		Ram Offset 0x184564ed0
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
		File Offset 0x04564380
		Ram Offset 0x184564f80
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
		File Offset 0x04563570
		Ram Offset 0x184564170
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
		File Offset 0x04564850
		Ram Offset 0x184565450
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
		File Offset 0x045633A0
		Ram Offset 0x184563fa0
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
		File Offset 0x04563300
		Ram Offset 0x184563f00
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
		File Offset 0x04564670
		Ram Offset 0x184565270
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
		File Offset 0x04564710
		Ram Offset 0x184565310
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
		File Offset 0x04563440
		Ram Offset 0x184564040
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
		File Offset 0x045647B0
		Ram Offset 0x1845653b0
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
		File Offset 0x04564090
		Ram Offset 0x184564c90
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
		File Offset 0x04564150
		Ram Offset 0x184564d50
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
		File Offset 0x04563F40
		Ram Offset 0x184564b40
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
		File Offset 0x04564CE0
		Ram Offset 0x1845658e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_FlushCommands:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04562A80
		Ram Offset 0x184563680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_FlushSampleLoading:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04562B00
		Ram Offset 0x184563700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_StartCommandCapture:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04564BB0
		Ram Offset 0x1845657b0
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
		File Offset 0x04564C60
		Ram Offset 0x184565860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_LoadCommandReplay:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04564210
		Ram Offset 0x184564e10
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
		File Offset 0x04562CB0
		Ram Offset 0x1845638b0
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
		File Offset 0x04562D40
		Ram Offset 0x184563940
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
		File Offset 0x045638C0
		Ram Offset 0x1845644c0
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
		File Offset 0x04563950
		Ram Offset 0x184564550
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
		File Offset 0x04563090
		Ram Offset 0x184563c90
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
		File Offset 0x04562EB0
		Ram Offset 0x184563ab0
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
		File Offset 0x045644C0
		Ram Offset 0x1845650c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_System_SetCallback:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x045645D0
		Ram Offset 0x1845651d0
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
		File Offset 0x04563C30
		Ram Offset 0x184564830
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
		File Offset 0x04564B20
		Ram Offset 0x184565720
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
		File Offset 0x045634E0
		Ram Offset 0x1845640e0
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
		File Offset 0x005C9050
		Ram Offset 0x1805c9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.IntPtr
			Default Value: 
	Method: hasHandle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04566AE0
		Ram Offset 0x1845676e0
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04564DE0
		Ram Offset 0x1845659e0
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04566BD0
		Ram Offset 0x1845677d0
		Virtual Method Slot: 65535
