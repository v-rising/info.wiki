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
		File Offset 0x02FEB770
		Ram Offset 0x182fec970
		Virtual Method Slot: 65535

	Method: getSystemObject:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEB4D0
		Ram Offset 0x182fec6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: FMOD.System
			Default Value: 
	Method: addInput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FE9FC0
		Ram Offset 0x182feb1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: FMOD.DSP
			Default Value: 
	Method: addInput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FE9F10
		Ram Offset 0x182feb110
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
		File Offset 0x02FEA150
		Ram Offset 0x182feb350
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
		File Offset 0x02FEA0B0
		Ram Offset 0x182feb2b0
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
		File Offset 0x02FEACC0
		Ram Offset 0x182febec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numinputs
			Type: System.Int32
			Default Value: 
	Method: getNumOutputs:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEAD50
		Ram Offset 0x182febf50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numoutputs
			Type: System.Int32
			Default Value: 
	Method: getInput:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEA7F0
		Ram Offset 0x182feb9f0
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
		File Offset 0x02FEAF40
		Ram Offset 0x182fec140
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
		File Offset 0x02FEB870
		Ram Offset 0x182feca70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: getActive:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEA1F0
		Ram Offset 0x182feb3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: setBypass:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEB900
		Ram Offset 0x182fecb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bypass
			Type: System.Boolean
			Default Value: 
	Method: getBypass:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEA290
		Ram Offset 0x182feb490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bypass
			Type: System.Boolean
			Default Value: 
	Method: setWetDryMix:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEBE60
		Ram Offset 0x182fed060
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
		File Offset 0x02FEB680
		Ram Offset 0x182fec880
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
		File Offset 0x02FEB990
		Ram Offset 0x182fecb90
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
		File Offset 0x02FEA3D0
		Ram Offset 0x182feb5d0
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
		File Offset 0x02FEAE70
		Ram Offset 0x182fec070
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
		File Offset 0x02FEB7F0
		Ram Offset 0x182fec9f0
		Virtual Method Slot: 65535

	Method: setParameterFloat:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEBC90
		Ram Offset 0x182fece90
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
		File Offset 0x02FEBD30
		Ram Offset 0x182fecf30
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
		File Offset 0x02FEBAD0
		Ram Offset 0x182feccd0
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
		File Offset 0x02FEBB70
		Ram Offset 0x182fecd70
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
		File Offset 0x02FEB1A0
		Ram Offset 0x182fec3a0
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
		File Offset 0x02FEB410
		Ram Offset 0x182fec610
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
		File Offset 0x02FEAFE0
		Ram Offset 0x182fec1e0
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
		File Offset 0x02FEB0C0
		Ram Offset 0x182fec2c0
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
		File Offset 0x02FEADE0
		Ram Offset 0x182febfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numparams
			Type: System.Int32
			Default Value: 
	Method: getParameterInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEB260
		Ram Offset 0x182fec460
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
		File Offset 0x02FEA480
		Ram Offset 0x182feb680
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
		File Offset 0x02FEBF20
		Ram Offset 0x182fed120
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
		File Offset 0x02FEA5C0
		Ram Offset 0x182feb7c0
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
		File Offset 0x02FEA770
		Ram Offset 0x182feb970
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
		File Offset 0x02FEB560
		Ram Offset 0x182fec760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: FMOD.DSP_TYPE
			Default Value: 
	Method: getIdle:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEA520
		Ram Offset 0x182feb720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idle
			Type: System.Boolean
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEBDD0
		Ram Offset 0x182fecfd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEB5F0
		Ram Offset 0x182fec7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setMeteringEnabled:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FEBA30
		Ram Offset 0x182fecc30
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
		File Offset 0x02FEA890
		Ram Offset 0x182feba90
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
		File Offset 0x02FEABC0
		Ram Offset 0x182febdc0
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
		File Offset 0x02FEAAC0
		Ram Offset 0x182febcc0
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
		File Offset 0x02FEA950
		Ram Offset 0x182febb50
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
		File Offset 0x02FEA330
		Ram Offset 0x182feb530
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
		File Offset 0x02FE2B10
		Ram Offset 0x182fe3d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_GetSystemObject:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FE28B0
		Ram Offset 0x182fe3ab0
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
		File Offset 0x02FE16B0
		Ram Offset 0x182fe28b0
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
		File Offset 0x02FE1600
		Ram Offset 0x182fe2800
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
		File Offset 0x02FE1800
		Ram Offset 0x182fe2a00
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
		File Offset 0x02FE1760
		Ram Offset 0x182fe2960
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
		File Offset 0x02FE2200
		Ram Offset 0x182fe3400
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
		File Offset 0x02FE2290
		Ram Offset 0x182fe3490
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
		File Offset 0x02FE1D30
		Ram Offset 0x182fe2f30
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
		File Offset 0x02FE2480
		Ram Offset 0x182fe3680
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
		File Offset 0x02FE2C10
		Ram Offset 0x182fe3e10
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
		File Offset 0x02FE18A0
		Ram Offset 0x182fe2aa0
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
		File Offset 0x02FE2CA0
		Ram Offset 0x182fe3ea0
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
		File Offset 0x02FE1940
		Ram Offset 0x182fe2b40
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
		File Offset 0x02FE3180
		Ram Offset 0x182fe4380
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
		File Offset 0x02FE2A60
		Ram Offset 0x182fe3c60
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
		File Offset 0x02FE2D30
		Ram Offset 0x182fe3f30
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
		File Offset 0x02FE1A80
		Ram Offset 0x182fe2c80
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
		File Offset 0x02FE23B0
		Ram Offset 0x182fe35b0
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
		File Offset 0x02FE2B90
		Ram Offset 0x182fe3d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dsp
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_DSP_SetParameterFloat:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FE2FB0
		Ram Offset 0x182fe41b0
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
		File Offset 0x02FE3050
		Ram Offset 0x182fe4250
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
		File Offset 0x02FE2E70
		Ram Offset 0x182fe4070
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
		File Offset 0x02FE2F10
		Ram Offset 0x182fe4110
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
		File Offset 0x02FE26B0
		Ram Offset 0x182fe38b0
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
		File Offset 0x02FE2800
		Ram Offset 0x182fe3a00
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
		File Offset 0x02FE2520
		Ram Offset 0x182fe3720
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
		File Offset 0x02FE25F0
		Ram Offset 0x182fe37f0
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
		File Offset 0x02FE2320
		Ram Offset 0x182fe3520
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
		File Offset 0x02FE2760
		Ram Offset 0x182fe3960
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
		File Offset 0x02FE1B30
		Ram Offset 0x182fe2d30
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
		File Offset 0x02FE3240
		Ram Offset 0x182fe4440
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
		File Offset 0x02FE1C70
		Ram Offset 0x182fe2e70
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
		File Offset 0x02FE2940
		Ram Offset 0x182fe3b40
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
		File Offset 0x02FE1BD0
		Ram Offset 0x182fe2dd0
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
		File Offset 0x02FE30F0
		Ram Offset 0x182fe42f0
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
		File Offset 0x02FE29D0
		Ram Offset 0x182fe3bd0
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
		File Offset 0x02FE2DD0
		Ram Offset 0x182fe3fd0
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
		File Offset 0x02FE1DD0
		Ram Offset 0x182fe2fd0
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
		File Offset 0x02FE2100
		Ram Offset 0x182fe3300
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
		File Offset 0x02FE2000
		Ram Offset 0x182fe3200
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
		File Offset 0x02FE1E90
		Ram Offset 0x182fe3090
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
		File Offset 0x02FE19E0
		Ram Offset 0x182fe2be0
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
		File Offset 0x02FEB730
		Ram Offset 0x182fec930
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FEA070
		Ram Offset 0x182feb270
		Virtual Method Slot: 65535
