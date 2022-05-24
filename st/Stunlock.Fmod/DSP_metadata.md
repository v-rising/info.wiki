Type: FMOD.DSP:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: release:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0480
		Ram Offset 0x1815d1080
		Virtual Method Slot: 65535

	Method: getSystemObject:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D01E0
		Ram Offset 0x1815d0de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: FMOD.System
			Default Value: 
	Method: addInput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CECD0
		Ram Offset 0x1815cf8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: FMOD.DSP
			Default Value: 
	Method: addInput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CEC20
		Ram Offset 0x1815cf820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: FMOD.DSP
			Default Value: 
		Parameter 1:
			Name: connection
			Type: FMOD.DSPConnection
			Default Value: 
		Parameter 2:
			Name: type
			Type: FMOD.DSPCONNECTION_TYPE
			Default Value: 0
	Method: disconnectFrom:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CEE60
		Ram Offset 0x1815cfa60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: FMOD.DSP
			Default Value: 
		Parameter 1:
			Name: connection
			Type: FMOD.DSPConnection
			Default Value: 
	Method: disconnectAll:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CEDC0
		Ram Offset 0x1815cf9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputs
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: outputs
			Type: System.Boolean
			Default Value: 
	Method: getNumInputs:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF9D0
		Ram Offset 0x1815d05d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numinputs
			Type: System.Int32
			Default Value: 
	Method: getNumOutputs:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CFA60
		Ram Offset 0x1815d0660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numoutputs
			Type: System.Int32
			Default Value: 
	Method: getInput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF500
		Ram Offset 0x1815d0100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: input
			Type: FMOD.DSP
			Default Value: 
		Parameter 2:
			Name: inputconnection
			Type: FMOD.DSPConnection
			Default Value: 
	Method: getOutput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CFC50
		Ram Offset 0x1815d0850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: output
			Type: FMOD.DSP
			Default Value: 
		Parameter 2:
			Name: outputconnection
			Type: FMOD.DSPConnection
			Default Value: 
	Method: setActive:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0580
		Ram Offset 0x1815d1180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: getActive:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CEF00
		Ram Offset 0x1815cfb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: setBypass:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0610
		Ram Offset 0x1815d1210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bypass
			Type: System.Boolean
			Default Value: 
	Method: getBypass:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CEFA0
		Ram Offset 0x1815cfba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bypass
			Type: System.Boolean
			Default Value: 
	Method: setWetDryMix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0B70
		Ram Offset 0x1815d1770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prewet
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: postwet
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: dry
			Type: System.Single
			Default Value: 
	Method: getWetDryMix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0390
		Ram Offset 0x1815d0f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prewet
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: postwet
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: dry
			Type: System.Single
			Default Value: 
	Method: setChannelFormat:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D06A0
		Ram Offset 0x1815d12a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelmask
			Type: FMOD.CHANNELMASK
			Default Value: 
		Parameter 1:
			Name: numchannels
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: source_speakermode
			Type: FMOD.SPEAKERMODE
			Default Value: 
	Method: getChannelFormat:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF0E0
		Ram Offset 0x1815cfce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: channelmask
			Type: FMOD.CHANNELMASK
			Default Value: 
		Parameter 1:
			Name: numchannels
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: source_speakermode
			Type: FMOD.SPEAKERMODE
			Default Value: 
	Method: getOutputChannelFormat:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CFB80
		Ram Offset 0x1815d0780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inmask
			Type: FMOD.CHANNELMASK
			Default Value: 
		Parameter 1:
			Name: inchannels
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: inspeakermode
			Type: FMOD.SPEAKERMODE
			Default Value: 
		Parameter 3:
			Name: outmask
			Type: FMOD.CHANNELMASK
			Default Value: 
		Parameter 4:
			Name: outchannels
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: outspeakermode
			Type: FMOD.SPEAKERMODE
			Default Value: 
	Method: reset:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0500
		Ram Offset 0x1815d1100
		Virtual Method Slot: 65535

	Method: setParameterFloat:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D09A0
		Ram Offset 0x1815d15a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: setParameterInt:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0A40
		Ram Offset 0x1815d1640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: setParameterBool:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D07E0
		Ram Offset 0x1815d13e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: setParameterData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0880
		Ram Offset 0x1815d1480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: data
			Type: System.Byte[]
			Default Value: 
	Method: getParameterFloat:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CFEB0
		Ram Offset 0x1815d0ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: getParameterInt:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0120
		Ram Offset 0x1815d0d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: getParameterBool:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CFCF0
		Ram Offset 0x1815d08f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: getParameterData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CFDD0
		Ram Offset 0x1815d09d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: data
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.UInt32
			Default Value: 
	Method: getNumParameters:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CFAF0
		Ram Offset 0x1815d06f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numparams
			Type: System.Int32
			Default Value: 
	Method: getParameterInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CFF70
		Ram Offset 0x1815d0b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: desc
			Type: FMOD.DSP_PARAMETER_DESC
			Default Value: 
	Method: getDataParameterIndex:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF190
		Ram Offset 0x1815cfd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: datatype
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: showConfigDialog:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0C30
		Ram Offset 0x1815d1830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hwnd
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: getInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF2D0
		Ram Offset 0x1815cfed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: version
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: channels
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: configwidth
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: configheight
			Type: System.Int32
			Default Value: 
	Method: getInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF480
		Ram Offset 0x1815d0080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: version
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: channels
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: configwidth
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: configheight
			Type: System.Int32
			Default Value: 
	Method: getType:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0270
		Ram Offset 0x1815d0e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: FMOD.DSP_TYPE
			Default Value: 
	Method: getIdle:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF230
		Ram Offset 0x1815cfe30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idle
			Type: System.Boolean
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0AE0
		Ram Offset 0x1815d16e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0300
		Ram Offset 0x1815d0f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setMeteringEnabled:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015D0740
		Ram Offset 0x1815d1340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputEnabled
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: outputEnabled
			Type: System.Boolean
			Default Value: 
	Method: getMeteringEnabled:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF5A0
		Ram Offset 0x1815d01a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputEnabled
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: outputEnabled
			Type: System.Boolean
			Default Value: 
	Method: getMeteringInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF8D0
		Ram Offset 0x1815d04d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zero
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: outputInfo
			Type: FMOD.DSP_METERING_INFO
			Default Value: 
	Method: getMeteringInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF7D0
		Ram Offset 0x1815d03d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputInfo
			Type: FMOD.DSP_METERING_INFO
			Default Value: 
		Parameter 1:
			Name: zero
			Type: System.IntPtr
			Default Value: 
	Method: getMeteringInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF660
		Ram Offset 0x1815d0260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputInfo
			Type: FMOD.DSP_METERING_INFO
			Default Value: 
		Parameter 1:
			Name: outputInfo
			Type: FMOD.DSP_METERING_INFO
			Default Value: 
	Method: getCPUUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015CF040
		Ram Offset 0x1815cfc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: exclusive
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: inclusive
			Type: System.UInt32
			Default Value: 
	Method: FMOD5_DSP_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7820
		Ram Offset 0x1815c8420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_GetSystemObject:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C75C0
		Ram Offset 0x1815c81c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: system
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_AddInput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C63C0
		Ram Offset 0x1815c6fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: input
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: zero
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: type
			Type: FMOD.DSPCONNECTION_TYPE
			Default Value: 
	Method: FMOD5_DSP_AddInput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C6310
		Ram Offset 0x1815c6f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: input
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: connection
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: type
			Type: FMOD.DSPCONNECTION_TYPE
			Default Value: 
	Method: FMOD5_DSP_DisconnectFrom:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C6510
		Ram Offset 0x1815c7110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: connection
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_DisconnectAll:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C6470
		Ram Offset 0x1815c7070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inputs
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: outputs
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_DSP_GetNumInputs:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C6F10
		Ram Offset 0x1815c7b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numinputs
			Type: System.Int32
			Default Value: 
	Method: FMOD5_DSP_GetNumOutputs:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C6FA0
		Ram Offset 0x1815c7ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numoutputs
			Type: System.Int32
			Default Value: 
	Method: FMOD5_DSP_GetInput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C6A40
		Ram Offset 0x1815c7640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: input
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: inputconnection
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_GetOutput:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7190
		Ram Offset 0x1815c7d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: output
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: outputconnection
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_SetActive:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7920
		Ram Offset 0x1815c8520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_DSP_GetActive:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C65B0
		Ram Offset 0x1815c71b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_DSP_SetBypass:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C79B0
		Ram Offset 0x1815c85b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: bypass
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_DSP_GetBypass:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C6650
		Ram Offset 0x1815c7250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: bypass
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_DSP_SetWetDryMix:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7E90
		Ram Offset 0x1815c8a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: prewet
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: postwet
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: dry
			Type: System.Single
			Default Value: 
	Method: FMOD5_DSP_GetWetDryMix:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7770
		Ram Offset 0x1815c8370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: prewet
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: postwet
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: dry
			Type: System.Single
			Default Value: 
	Method: FMOD5_DSP_SetChannelFormat:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7A40
		Ram Offset 0x1815c8640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: channelmask
			Type: FMOD.CHANNELMASK
			Default Value: 
		Parameter 2:
			Name: numchannels
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: source_speakermode
			Type: FMOD.SPEAKERMODE
			Default Value: 
	Method: FMOD5_DSP_GetChannelFormat:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C6790
		Ram Offset 0x1815c7390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: channelmask
			Type: FMOD.CHANNELMASK
			Default Value: 
		Parameter 2:
			Name: numchannels
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: source_speakermode
			Type: FMOD.SPEAKERMODE
			Default Value: 
	Method: FMOD5_DSP_GetOutputChannelFormat:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C70C0
		Ram Offset 0x1815c7cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inmask
			Type: FMOD.CHANNELMASK
			Default Value: 
		Parameter 2:
			Name: inchannels
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: inspeakermode
			Type: FMOD.SPEAKERMODE
			Default Value: 
		Parameter 4:
			Name: outmask
			Type: FMOD.CHANNELMASK
			Default Value: 
		Parameter 5:
			Name: outchannels
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: outspeakermode
			Type: FMOD.SPEAKERMODE
			Default Value: 
	Method: FMOD5_DSP_Reset:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C78A0
		Ram Offset 0x1815c84a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_SetParameterFloat:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7CC0
		Ram Offset 0x1815c88c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
	Method: FMOD5_DSP_SetParameterInt:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7D60
		Ram Offset 0x1815c8960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: FMOD5_DSP_SetParameterBool:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7B80
		Ram Offset 0x1815c8780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_DSP_SetParameterData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7C20
		Ram Offset 0x1815c8820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: data
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: length
			Type: System.UInt32
			Default Value: 
	Method: FMOD5_DSP_GetParameterFloat:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C73C0
		Ram Offset 0x1815c7fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: valuestr
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: valuestrlen
			Type: System.Int32
			Default Value: 
	Method: FMOD5_DSP_GetParameterInt:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7510
		Ram Offset 0x1815c8110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: valuestr
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: valuestrlen
			Type: System.Int32
			Default Value: 
	Method: FMOD5_DSP_GetParameterBool:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7230
		Ram Offset 0x1815c7e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: valuestr
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: valuestrlen
			Type: System.Int32
			Default Value: 
	Method: FMOD5_DSP_GetParameterData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7300
		Ram Offset 0x1815c7f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: data
			Type: System.IntPtr
			Default Value: 
		Parameter 3:
			Name: length
			Type: System.UInt32
			Default Value: 
		Parameter 4:
			Name: valuestr
			Type: System.IntPtr
			Default Value: 
		Parameter 5:
			Name: valuestrlen
			Type: System.Int32
			Default Value: 
	Method: FMOD5_DSP_GetNumParameters:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7030
		Ram Offset 0x1815c7c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: numparams
			Type: System.Int32
			Default Value: 
	Method: FMOD5_DSP_GetParameterInfo:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7470
		Ram Offset 0x1815c8070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: desc
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_GetDataParameterIndex:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C6840
		Ram Offset 0x1815c7440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: datatype
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: FMOD5_DSP_ShowConfigDialog:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7F50
		Ram Offset 0x1815c8b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: hwnd
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_DSP_GetInfo:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C6980
		Ram Offset 0x1815c7580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: version
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: channels
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: configwidth
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: configheight
			Type: System.Int32
			Default Value: 
	Method: FMOD5_DSP_GetType:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7650
		Ram Offset 0x1815c8250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: type
			Type: FMOD.DSP_TYPE
			Default Value: 
	Method: FMOD5_DSP_GetIdle:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C68E0
		Ram Offset 0x1815c74e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: idle
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_DSP_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C7E00
		Ram Offset 0x1815c8a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015C76E0
		Ram Offset 0x1815c82e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_SetMeteringEnabled:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C7AE0
		Ram Offset 0x1815c86e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inputEnabled
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: outputEnabled
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_DSP_GetMeteringEnabled:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C6AE0
		Ram Offset 0x1815c76e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inputEnabled
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: outputEnabled
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_DSP_GetMeteringInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C6E10
		Ram Offset 0x1815c7a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: zero
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: outputInfo
			Type: FMOD.DSP_METERING_INFO
			Default Value: 
	Method: FMOD5_DSP_GetMeteringInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C6D10
		Ram Offset 0x1815c7910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inputInfo
			Type: FMOD.DSP_METERING_INFO
			Default Value: 
		Parameter 2:
			Name: zero
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_GetMeteringInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C6BA0
		Ram Offset 0x1815c77a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: inputInfo
			Type: FMOD.DSP_METERING_INFO
			Default Value: 
		Parameter 2:
			Name: outputInfo
			Type: FMOD.DSP_METERING_INFO
			Default Value: 
	Method: FMOD5_DSP_GetCPUUsage:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015C66F0
		Ram Offset 0x1815c72f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: exclusive
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: inclusive
			Type: System.UInt32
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
		File Offset 0x015D0440
		Ram Offset 0x1815d1040
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015CED80
		Ram Offset 0x1815cf980
		Virtual Method Slot: 65535
