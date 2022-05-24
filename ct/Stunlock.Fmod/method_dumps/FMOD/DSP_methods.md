Type: DSP


	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT release()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getSystemObject(FMOD.System& system)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT addInput(FMOD.DSP input)
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT addInput(FMOD.DSP input, FMOD.DSPConnection& connection, FMOD.DSPCONNECTION_TYPE type)
		System.Int32 local4 = type.value__
		. = 10
		. = 18
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT disconnectFrom(FMOD.DSP target, FMOD.DSPConnection connection)
		. = 10
		. = 24
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT disconnectAll(System.Boolean inputs, System.Boolean outputs)
		. = 10
		. = 23
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getNumInputs(System.Int32& numinputs)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getNumOutputs(System.Int32& numoutputs)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getInput(System.Int32 index, FMOD.DSP& input, FMOD.DSPConnection& inputconnection)
		. = 10
		. = 18
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getOutput(System.Int32 index, FMOD.DSP& output, FMOD.DSPConnection& outputconnection)
		. = 10
		. = 19
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT setActive(System.Boolean active)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getActive(System.Boolean& active)
		System.Boolean local11 =  != 0
		active.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT setBypass(System.Boolean bypass)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getBypass(System.Boolean& bypass)
		System.Boolean local11 =  != 0
		bypass.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT setWetDryMix(System.Single prewet, System.Single postwet, System.Single dry)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getWetDryMix(System.Single& prewet, System.Single& postwet, System.Single& dry)
		. = 10
		. = 22
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT setChannelFormat(FMOD.CHANNELMASK channelmask, System.Int32 numchannels, FMOD.SPEAKERMODE source_speakermode)
		System.Int32 local4 = source_speakermode.value__
		System.UInt32 local5 = channelmask.value__
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getChannelFormat(FMOD.CHANNELMASK& channelmask, System.Int32& numchannels, FMOD.SPEAKERMODE& source_speakermode)
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getOutputChannelFormat(FMOD.CHANNELMASK inmask, System.Int32 inchannels, FMOD.SPEAKERMODE inspeakermode, FMOD.CHANNELMASK& outmask, System.Int32& outchannels, FMOD.SPEAKERMODE& outspeakermode)
		System.Int32 local7 = inspeakermode.value__
		System.UInt32 local8 = inmask.value__
		. = 10
		. = 32
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT reset()
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT setParameterFloat(System.Int32 index, System.Single value)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT setParameterInt(System.Int32 index, System.Int32 value)
		. = 10
		. = 25
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT setParameterBool(System.Int32 index, System.Boolean value)
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT setParameterData(System.Int32 index, System.Byte[] data)

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<System.Byte>()
		System.Int32 length = data.Length
		return constant17
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getParameterFloat(System.Int32 index, System.Single& value)
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getParameterInt(System.Int32 index, System.Int32& value)
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getParameterBool(System.Int32 index, System.Boolean& value)
		System.Boolean local14 =  != 0
		value.m_value = local14
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getParameterData(System.Int32 index, System.IntPtr& data, System.UInt32& length)
		return constant9



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getNumParameters(System.Int32& numparams)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getParameterInfo(System.Int32 index, FMOD.DSP_PARAMETER_DESC& desc)
		ulong local3 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'DSP_PARAMETER_DESC' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Object object = System.Runtime.InteropServices.Marshal.PtrToStructure(local3, typeFromHandle) //(IntPtr ptr, Type structureType)
		local15 = object
		desc.type = local15
		local16 = object
		desc.label = local16
		local17 = object
		desc.desc = local17
		local18 = object
		desc. = local18
		local19 = object
		desc. = local19
		return constant11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getDataParameterIndex(System.Int32 datatype, System.Int32& index)
		. = 10
		. = 31
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT showConfigDialog(System.IntPtr hwnd, System.Boolean show)
		. = 10
		. = 26
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getInfo(System.String& name, System.UInt32& version, System.Int32& channels, System.Int32& configwidth, System.Int32& configheight)
		ulong local7 = 0
		System.Int32 32 = 32

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(32) //(Int32 cb)

		FMOD.RESULT rESULT = FMOD.DSP.FMOD5_DSP_GetInfo()
		System.Int32 local13 = rESULT.value__
		ulong local14 = 0

		FMOD.StringHelper/ThreadSafeEncoding freeHelper = FMOD.StringHelper.GetFreeHelper()

		System.String string = freeHelper.stringFromNative(intPtr) //(IntPtr nativePtr)
		name. = string

		if (freeHelper != 0)
		endif
        

		if (constant19 != 0)
            goto INSN_182FEB965
        endif

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		System.Int32 local20 = rESULT.value__
		return local20
		throw new System.NullReferenceException()

		INSN_182FEB965:



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getInfo(System.UInt32& version, System.Int32& channels, System.Int32& configwidth, System.Int32& configheight)

		FMOD.RESULT rESULT = FMOD.DSP.FMOD5_DSP_GetInfo()
		return rESULT



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getType(FMOD.DSP_TYPE& type)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getIdle(System.Boolean& idle)
		System.Boolean local11 =  != 0
		idle.m_value = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT setUserData(System.IntPtr userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getUserData(System.IntPtr& userdata)
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT setMeteringEnabled(System.Boolean inputEnabled, System.Boolean outputEnabled)
		. = 10
		. = 28
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getMeteringEnabled(System.Boolean& inputEnabled, System.Boolean& outputEnabled)
		. = 10
		. = 28
		System.Boolean local9 =  != 0
		inputEnabled.m_value = local9
		System.Boolean local10 =  != 0
		outputEnabled.m_value = local10
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getMeteringInfo(System.IntPtr zero, FMOD.DSP_METERING_INFO& outputInfo)
		ulong local12 = 0
		outputInfo.numsamples = local12
		outputInfo.rmslevel = local12
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getMeteringInfo(FMOD.DSP_METERING_INFO& inputInfo, System.IntPtr zero)
		ulong local12 = 0
		inputInfo.numsamples = local12
		inputInfo.rmslevel = local12
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getMeteringInfo(FMOD.DSP_METERING_INFO& inputInfo, FMOD.DSP_METERING_INFO& outputInfo)
		ulong local9 = 0
		inputInfo.numsamples = local9
		inputInfo.rmslevel = local9
		ulong local11 = 0
		outputInfo.numsamples = local11
		outputInfo.rmslevel = local11
		return constant7



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	FMOD.RESULT getCPUUsage(System.UInt32& exclusive, System.UInt32& inclusive)
		. = 10
		. = 21
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_Release(System.IntPtr dsp)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetSystemObject(System.IntPtr dsp, System.IntPtr& system)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_AddInput(System.IntPtr dsp, System.IntPtr input, System.IntPtr zero, FMOD.DSPCONNECTION_TYPE type)
		System.Int32 local4 = type.value__
		. = 10
		. = 18
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_AddInput(System.IntPtr dsp, System.IntPtr input, System.IntPtr& connection, FMOD.DSPCONNECTION_TYPE type)
		System.Int32 local4 = type.value__
		. = 10
		. = 18
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_DisconnectFrom(System.IntPtr dsp, System.IntPtr target, System.IntPtr connection)
		. = 10
		. = 24
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_DisconnectAll(System.IntPtr dsp, System.Boolean inputs, System.Boolean outputs)
		. = 10
		. = 23
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetNumInputs(System.IntPtr dsp, System.Int32& numinputs)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetNumOutputs(System.IntPtr dsp, System.Int32& numoutputs)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetInput(System.IntPtr dsp, System.Int32 index, System.IntPtr& input, System.IntPtr& inputconnection)
		. = 10
		. = 18
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetOutput(System.IntPtr dsp, System.Int32 index, System.IntPtr& output, System.IntPtr& outputconnection)
		. = 10
		. = 19
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_SetActive(System.IntPtr dsp, System.Boolean active)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetActive(System.IntPtr dsp, System.Boolean& active)
		System.Boolean local11 =  != 0
		active.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_SetBypass(System.IntPtr dsp, System.Boolean bypass)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetBypass(System.IntPtr dsp, System.Boolean& bypass)
		System.Boolean local11 =  != 0
		bypass.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_SetWetDryMix(System.IntPtr dsp, System.Single prewet, System.Single postwet, System.Single dry)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetWetDryMix(System.IntPtr dsp, System.Single& prewet, System.Single& postwet, System.Single& dry)
		. = 10
		. = 22
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_SetChannelFormat(System.IntPtr dsp, FMOD.CHANNELMASK channelmask, System.Int32 numchannels, FMOD.SPEAKERMODE source_speakermode)
		System.Int32 local4 = source_speakermode.value__
		System.UInt32 local5 = channelmask.value__
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetChannelFormat(System.IntPtr dsp, FMOD.CHANNELMASK& channelmask, System.Int32& numchannels, FMOD.SPEAKERMODE& source_speakermode)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetOutputChannelFormat(System.IntPtr dsp, FMOD.CHANNELMASK inmask, System.Int32 inchannels, FMOD.SPEAKERMODE inspeakermode, FMOD.CHANNELMASK& outmask, System.Int32& outchannels, FMOD.SPEAKERMODE& outspeakermode)
		System.Int32 local7 = inspeakermode.value__
		System.UInt32 local8 = inmask.value__
		. = 10
		. = 32
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_Reset(System.IntPtr dsp)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_SetParameterFloat(System.IntPtr dsp, System.Int32 index, System.Single value)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_SetParameterInt(System.IntPtr dsp, System.Int32 index, System.Int32 value)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_SetParameterBool(System.IntPtr dsp, System.Int32 index, System.Boolean value)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_SetParameterData(System.IntPtr dsp, System.Int32 index, System.IntPtr data, System.UInt32 length)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetParameterFloat(System.IntPtr dsp, System.Int32 index, System.Single& value, System.IntPtr valuestr, System.Int32 valuestrlen)
		. = 10
		. = 27
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetParameterInt(System.IntPtr dsp, System.Int32 index, System.Int32& value, System.IntPtr valuestr, System.Int32 valuestrlen)
		. = 10
		. = 25
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetParameterBool(System.IntPtr dsp, System.Int32 index, System.Boolean& value, System.IntPtr valuestr, System.Int32 valuestrlen)
		. = 10
		. = 26
		System.Boolean local11 =  != 0
		value.m_value = local11
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetParameterData(System.IntPtr dsp, System.Int32 index, System.IntPtr& data, System.UInt32& length, System.IntPtr valuestr, System.Int32 valuestrlen)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetNumParameters(System.IntPtr dsp, System.Int32& numparams)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetParameterInfo(System.IntPtr dsp, System.Int32 index, System.IntPtr& desc)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetDataParameterIndex(System.IntPtr dsp, System.Int32 datatype, System.Int32& index)
		. = 10
		. = 31
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_ShowConfigDialog(System.IntPtr dsp, System.IntPtr hwnd, System.Boolean show)
		. = 10
		. = 26
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetInfo(System.IntPtr dsp, System.IntPtr name, System.UInt32& version, System.Int32& channels, System.Int32& configwidth, System.Int32& configheight)
		. = 10
		. = 17
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetType(System.IntPtr dsp, FMOD.DSP_TYPE& type)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetIdle(System.IntPtr dsp, System.Boolean& idle)
		System.Boolean local11 =  != 0
		idle.m_value = local11
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_SetUserData(System.IntPtr dsp, System.IntPtr userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetUserData(System.IntPtr dsp, System.IntPtr& userdata)
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_SetMeteringEnabled(System.IntPtr dsp, System.Boolean inputEnabled, System.Boolean outputEnabled)
		. = 10
		. = 28
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetMeteringEnabled(System.IntPtr dsp, System.Boolean& inputEnabled, System.Boolean& outputEnabled)
		. = 10
		. = 28
		System.Boolean local9 =  != 0
		inputEnabled.m_value = local9
		System.Boolean local10 =  != 0
		outputEnabled.m_value = local10
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetMeteringInfo(System.IntPtr dsp, System.IntPtr zero, FMOD.DSP_METERING_INFO& outputInfo)
		ulong local12 = 0
		outputInfo.numsamples = local12
		outputInfo.rmslevel = local12
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetMeteringInfo(System.IntPtr dsp, FMOD.DSP_METERING_INFO& inputInfo, System.IntPtr zero)
		ulong local12 = 0
		inputInfo.numsamples = local12
		inputInfo.rmslevel = local12
		return constant5



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetMeteringInfo(System.IntPtr dsp, FMOD.DSP_METERING_INFO& inputInfo, FMOD.DSP_METERING_INFO& outputInfo)
		ulong local9 = 0
		inputInfo.numsamples = local9
		inputInfo.rmslevel = local9
		ulong local11 = 0
		outputInfo.numsamples = local11
		outputInfo.rmslevel = local11
		return constant6



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	static FMOD.RESULT FMOD5_DSP_GetCPUUsage(System.IntPtr dsp, System.UInt32& exclusive, System.UInt32& inclusive)
		. = 10
		. = 21
		return constant4



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	System.Void .ctor(System.IntPtr ptr)
		this.handle = ptr
		return



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	System.Boolean hasHandle()

		[instruction error - managed method being called is null]
		return IntPtr



	Generated Pseudocode:

	Declaring Type: FMOD.DSP
	System.Void clearHandle()
		return
		return


