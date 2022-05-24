Type: TextToSpeech


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TextToSpeech
	System.Void .ctor(VivoxUnity.Client client)
		System.Collections.Generic.List`1<VivoxUnity.ITTSVoice> list = new System.Collections.Generic.List`1<VivoxUnity.ITTSVoice>()

		list..ctor()
		this._ttsAvailableVoices = list

		base..ctor()
		this._client = client
		VivoxUnity.Private.TTSMessageQueue tTSMessageQueue = new VivoxUnity.Private.TTSMessageQueue()
		System.Collections.Generic.List`1<VivoxUnity.TTSMessage> list2 = new System.Collections.Generic.List`1<VivoxUnity.TTSMessage>()

		list2..ctor()
		tTSMessageQueue._messages = list2

		tTSMessageQueue..ctor()
		tTSMessageQueue._parentTTS = this
		this._ttsMessages = tTSMessageQueue
		ulong local7 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		VivoxUnity.VxClient/HandleEventMessage handleEventMessage = new VivoxUnity.VxClient/HandleEventMessage()

		handleEventMessage..ctor(this, {'InstanceOnEventMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		instance.add_EventMessageReceived(handleEventMessage) //(HandleEventMessage value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TextToSpeech
	System.Void Finalize()

		this.CleanupTTS()

		[instruction error - managed method being called is null]

		if (constant2 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TextToSpeech
	System.Void InstanceOnEventMessageReceived(vx_evt_base_t eventMessage)
		ulong local2 = 0

		vx_event_type type = eventMessage.type

		if (eventMessage != 0)

		    if (eventMessage != 0)

		        if (type == 1)
		            System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		            ulong local14 = 0

		            System.Boolean boolean = System.IntPtr.op_Equality({'constant17' (constant value of type System.IntPtr)}, local14) //(IntPtr value1, IntPtr value2)
		            vx_evt_tts_injection_failed_t vx_evt_tts_injection_failed_t = new vx_evt_tts_injection_failed_t()
		            ulong local18 = 0

		            vx_evt_tts_injection_failed_t..ctor({'constant17' (constant value of type System.IntPtr)}, local18) //(IntPtr cPtr, Boolean cMemoryOwn)

		            System.UInt32 utterance_id = vx_evt_tts_injection_failed_t.utterance_id

		            VivoxUnity.TTSMessage tTSMessageFromEvt = this.GetTTSMessageFromEvt(utterance_id) //(UInt32 utteranceId)

		            if (tTSMessageFromEvt != 0)
                        goto INSN_1819740DC
                    endif
		        else
		            System.Runtime.InteropServices.HandleRef swigCPtr2 = eventMessage.swigCPtr
		            ulong local33 = 0

		            System.Boolean boolean2 = System.IntPtr.op_Equality({'constant37' (constant value of type System.IntPtr)}, local33) //(IntPtr value1, IntPtr value2)
		            vx_evt_tts_injection_ended_t vx_evt_tts_injection_ended_t = new vx_evt_tts_injection_ended_t()
		            ulong local37 = 0

		            vx_evt_tts_injection_ended_t..ctor({'constant37' (constant value of type System.IntPtr)}, local37) //(IntPtr cPtr, Boolean cMemoryOwn)

		            System.UInt32 utterance_id2 = vx_evt_tts_injection_ended_t.utterance_id

		            VivoxUnity.TTSMessage tTSMessageFromEvt2 = this.GetTTSMessageFromEvt(utterance_id2) //(UInt32 utteranceId)

		            if (tTSMessageFromEvt2 == 0)
                        goto INSN_1819740C9
                    endif
		            VivoxUnity.Private.TTSMessageQueue _ttsMessages = this._ttsMessages

		            _ttsMessages.Cleanup(tTSMessageFromEvt2) //(TTSMessage message)
		            return
		        endif
                

		        this.HandleTTSInjectionStarted(eventMessage) //(vx_evt_base_t eventMessage)
		        return
		    endif
            
		endif
        
		return

		INSN_1819740DC:
		throw new System.NullReferenceException()

		type.Cleanup(local2) //(TTSMessage message)
		throw new System.NullReferenceException()

		vx_tts_status status = .status
		System.Int32 local50 = status.value__
		VivoxUnity.VivoxApiException vivoxApiException = new VivoxUnity.VivoxApiException()

		vivoxApiException..ctor(local50) //(Int32 statusCode)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TextToSpeech
	System.Void HandleTTSInjectionStarted(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local12 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)
		vx_evt_tts_injection_started_t vx_evt_tts_injection_started_t = new vx_evt_tts_injection_started_t()
		ulong local16 = 0

		vx_evt_tts_injection_started_t..ctor({'constant16' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.UInt32 utterance_id = vx_evt_tts_injection_started_t.utterance_id

		VivoxUnity.TTSMessage tTSMessageFromEvt = this.GetTTSMessageFromEvt(utterance_id) //(UInt32 utteranceId)

		if (tTSMessageFromEvt != 0)

		    System.UInt32 num_consumers = vx_evt_tts_injection_started_t.num_consumers
		    tTSMessageFromEvt._numConsumers = num_consumers

		    tTSMessageFromEvt.OnPropertyChanged("NumConsumers") //(String propertyName)

		    System.Double utterance_duration = vx_evt_tts_injection_started_t.utterance_duration

		    tTSMessageFromEvt.OnPropertyChanged("Duration") //(String propertyName)
		    tTSMessageFromEvt._state = 2

		    tTSMessageFromEvt.OnPropertyChanged("State") //(String propertyName)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TextToSpeech
	System.Void HandleTTSInjectionEnded(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local12 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)
		vx_evt_tts_injection_ended_t vx_evt_tts_injection_ended_t = new vx_evt_tts_injection_ended_t()
		ulong local16 = 0

		vx_evt_tts_injection_ended_t..ctor({'constant16' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.UInt32 utterance_id = vx_evt_tts_injection_ended_t.utterance_id

		VivoxUnity.TTSMessage tTSMessageFromEvt = this.GetTTSMessageFromEvt(utterance_id) //(UInt32 utteranceId)

		if (tTSMessageFromEvt != 0)
		    VivoxUnity.Private.TTSMessageQueue _ttsMessages = this._ttsMessages

		    _ttsMessages.Cleanup(tTSMessageFromEvt) //(TTSMessage message)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TextToSpeech
	System.Void HandleTTSInjectionFailed(vx_evt_base_t eventMessage)
		System.Runtime.InteropServices.HandleRef swigCPtr = eventMessage.swigCPtr
		ulong local12 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)
		vx_evt_tts_injection_failed_t vx_evt_tts_injection_failed_t = new vx_evt_tts_injection_failed_t()
		ulong local16 = 0

		vx_evt_tts_injection_failed_t..ctor({'constant16' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)

		System.UInt32 utterance_id = vx_evt_tts_injection_failed_t.utterance_id

		VivoxUnity.TTSMessage tTSMessageFromEvt = this.GetTTSMessageFromEvt(utterance_id) //(UInt32 utteranceId)

		if (tTSMessageFromEvt == 0)
		    return
		endif
        
		throw new System.NullReferenceException()

		tTSMessageFromEvt.Cleanup(tTSMessageFromEvt) //(TTSMessage message)
		throw new System.NullReferenceException()

		vx_tts_status status = vx_evt_tts_injection_failed_t.status
		System.Int32 local26 = status.value__
		VivoxUnity.VivoxApiException vivoxApiException = new VivoxUnity.VivoxApiException()

		vivoxApiException..ctor(local26) //(Int32 statusCode)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TextToSpeech
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_181974383
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_181974383:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TextToSpeech
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_181974423
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_181974423:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TextToSpeech
	VivoxUnity.TTSMessage GetTTSMessageFromEvt(System.UInt32 utteranceId)
		VivoxUnity.Private.TextToSpeech/<>c__DisplayClass29_0 enumeratorInstance = new VivoxUnity.Private.TextToSpeech/<>c__DisplayClass29_0()

		enumeratorInstance..ctor()
		enumeratorInstance.utteranceId = utteranceId
		VivoxUnity.Private.TTSMessageQueue _ttsMessages = this._ttsMessages
		System.Func`2<VivoxUnity.TTSMessage,System.Boolean> func = new System.Func`2<VivoxUnity.TTSMessage,System.Boolean>()

		func..ctor(enumeratorInstance, {'<GetTTSMessageFromEvt>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		VivoxUnity.TTSMessage tTSMessage = System.Linq.Enumerable.FirstOrDefault<VivoxUnity.TTSMessage>(_ttsMessages, func) //(IEnumerable`1 source, Func`2 predicate)
		return tTSMessage
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.TextToSpeech
	System.Void CleanupTTS()
		System.Collections.Generic.List`1<VivoxUnity.ITTSVoice> _ttsAvailableVoices = this._ttsAvailableVoices

		_ttsAvailableVoices.Clear()
		VivoxUnity.Private.TTSMessageQueue _ttsMessages = this._ttsMessages
		ulong local5 = 0

		_ttsMessages.Cleanup(local5) //(TTSMessage message)
		ulong local6 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		VivoxUnity.VxClient/HandleEventMessage handleEventMessage = new VivoxUnity.VxClient/HandleEventMessage()

		handleEventMessage..ctor(this, {'InstanceOnEventMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		instance.remove_EventMessageReceived(handleEventMessage) //(HandleEventMessage value)
		return
		throw new System.NullReferenceException()


