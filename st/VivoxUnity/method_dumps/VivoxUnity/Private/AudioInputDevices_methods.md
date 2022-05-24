Type: AudioInputDevices


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Int32 ConvertGain(System.Int32 gain)
		return 



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void .ctor(VivoxUnity.VxClient client)
		this.DefaultSystemDevice = "Default System Device"
		this.DefaultCommunicationDevice = "Default Communication Device"
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> readWriteDictionary = new VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice>()

		readWriteDictionary..ctor()
		this._devices = readWriteDictionary

		base.Initialize()
		this._client = client
		VivoxUnity.Private.AudioDevice audioDevice = new VivoxUnity.Private.AudioDevice()

		audioDevice..ctor()
		System.String defaultSystemDevice = this.DefaultSystemDevice
		audioDevice.<Key>k__BackingField = defaultSystemDevice
		System.String defaultSystemDevice2 = this.DefaultSystemDevice
		audioDevice.<Name>k__BackingField = defaultSystemDevice2
		this._defaultSystemDevice = audioDevice
		VivoxUnity.Private.AudioDevice audioDevice2 = new VivoxUnity.Private.AudioDevice()

		audioDevice2..ctor()
		System.String defaultCommunicationDevice = this.DefaultCommunicationDevice
		audioDevice2.<Key>k__BackingField = defaultCommunicationDevice
		System.String defaultCommunicationDevice2 = this.DefaultCommunicationDevice
		audioDevice2.<Name>k__BackingField = defaultCommunicationDevice2
		this._defaultCommunicationDevice = audioDevice2
		VivoxUnity.Private.AudioDevice audioDevice3 = new VivoxUnity.Private.AudioDevice()

		audioDevice3..ctor()
		System.String defaultSystemDevice3 = this.DefaultSystemDevice
		audioDevice3.<Key>k__BackingField = defaultSystemDevice3
		System.String defaultSystemDevice4 = this.DefaultSystemDevice
		audioDevice3.<Name>k__BackingField = defaultSystemDevice4
		this._currentSystemDevice = audioDevice3
		VivoxUnity.Private.AudioDevice audioDevice4 = new VivoxUnity.Private.AudioDevice()

		audioDevice4..ctor()
		System.String defaultCommunicationDevice3 = this.DefaultCommunicationDevice
		audioDevice4.<Key>k__BackingField = defaultCommunicationDevice3
		System.String defaultCommunicationDevice4 = this.DefaultCommunicationDevice
		audioDevice4.<Name>k__BackingField = defaultCommunicationDevice4
		this._currentCommunicationDevice = audioDevice4
		VivoxUnity.Private.AudioDevice _defaultSystemDevice = this._defaultSystemDevice
		this._activeDevice = _defaultSystemDevice
		ulong local21 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		VivoxUnity.VxClient/HandleEventMessage handleEventMessage = new VivoxUnity.VxClient/HandleEventMessage()

		handleEventMessage..ctor(this, {'OnEventMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		instance.add_EventMessageReceived(handleEventMessage) //(HandleEventMessage value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void Finalize()
		ulong local3 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		VivoxUnity.VxClient/HandleEventMessage handleEventMessage = new VivoxUnity.VxClient/HandleEventMessage()

		handleEventMessage..ctor(this, {'OnEventMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		instance.remove_EventMessageReceived(handleEventMessage) //(HandleEventMessage value)

		[instruction error - managed method being called is null]

		if (constant9 == 0)
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_181963FD3
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_181963FD3:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_181964073
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_181964073:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	VivoxUnity.IAudioDevice get_ActiveDevice()
		VivoxUnity.Private.AudioDevice _activeDevice = this._activeDevice
		return _activeDevice



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	VivoxUnity.IReadOnlyDictionary`2<System.String,VivoxUnity.IAudioDevice> get_AvailableDevices()
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices = this._devices
		return _devices



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.IAsyncResult BeginSetActiveDevice(VivoxUnity.IAudioDevice device, System.AsyncCallback callback)
		VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass31_0 enumeratorInstance = new VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass31_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.device = device

		if (enumeratorInstance.device != 0)
		    VivoxUnity.AsyncNoResult asyncNoResult = new VivoxUnity.AsyncNoResult()

		    asyncNoResult..ctor()
		    asyncNoResult.<Callback>k__BackingField = callback
		    asyncNoResult.<CompletedSynchronously>k__BackingField = False
		    enumeratorInstance.result = asyncNoResult
		    vx_req_aux_set_capture_device_t vx_req_aux_set_capture_device_t = new vx_req_aux_set_capture_device_t()

		    vx_req_aux_set_capture_device_t..ctor()
		    enumeratorInstance.request = vx_req_aux_set_capture_device_t
		    VivoxUnity.IAudioDevice device = enumeratorInstance.device
		    vx_req_aux_set_capture_device_t request = enumeratorInstance.request

		    request.set_capture_device_specifier()
		    vx_req_aux_set_capture_device_t request2 = enumeratorInstance.request
		    VivoxUnity.VxClient _client = this._client

		    vx_req_base_t vx_req_base_t = vx_req_aux_set_capture_device_t.op_Implicit(request2) //(vx_req_aux_set_capture_device_t t)
		    System.AsyncCallback asyncCallback = new System.AsyncCallback()

		    asyncCallback..ctor(enumeratorInstance, {'<BeginSetActiveDevice>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.IAsyncResult iAsyncResult = _client.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		    return iAsyncResult
		    throw new System.NullReferenceException()
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void EndSetActiveDevice(System.IAsyncResult result)
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local2 = 0

		if (result != 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == AsyncNoResult)
		    else
		        ulong local4 = 0
		    endif
            

		    if (result == 0)
                goto INSN_181963512
            endif

		    if ( != 0)
                goto INSN_1819634EF
            endif
		    return

		    INSN_1819634EF:
		endif
        



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void set_VolumeAdjustment(System.Int32 value)
		VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass35_0 enumeratorInstance = new VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass35_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		if ( <= 100)

		    if (value != this._audioGain)
		        System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged
		        this._audioGain = value

		        if (propertyChanged != 0)
		            System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		            propertyChangedEventArgs..ctor("VolumeAdjustment") //(String propertyName)

		            propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		        endif
                
		        vx_req_aux_set_mic_level_t vx_req_aux_set_mic_level_t = new vx_req_aux_set_mic_level_t()

		        vx_req_aux_set_mic_level_t..ctor()
		        enumeratorInstance.request = vx_req_aux_set_mic_level_t
		        vx_req_aux_set_mic_level_t request = enumeratorInstance.request

		        request.set_level()
		        vx_req_aux_set_mic_level_t request2 = enumeratorInstance.request
		        VivoxUnity.VxClient _client = this._client

		        vx_req_base_t vx_req_base_t = vx_req_aux_set_mic_level_t.op_Implicit(request2) //(vx_req_aux_set_mic_level_t t)
		        System.AsyncCallback asyncCallback = new System.AsyncCallback()

		        asyncCallback..ctor(enumeratorInstance, {'<set_VolumeAdjustment>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.IAsyncResult iAsyncResult = _client.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		    endif
            
		    return
		    throw new System.NullReferenceException()
		endif
        
		System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		argumentOutOfRangeException..ctor()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.IAsyncResult BeginRefresh(System.AsyncCallback callback)

		if (constant1 == 0)
		endif
        
		VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass39_0 enumeratorInstance = new VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass39_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		VivoxUnity.AsyncNoResult asyncNoResult = new VivoxUnity.AsyncNoResult()

		asyncNoResult..ctor()
		asyncNoResult.<Callback>k__BackingField = callback
		asyncNoResult.<CompletedSynchronously>k__BackingField = False
		enumeratorInstance.result = asyncNoResult
		vx_req_aux_get_capture_devices_t vx_req_aux_get_capture_devices_t = new vx_req_aux_get_capture_devices_t()

		vx_req_aux_get_capture_devices_t..ctor()
		enumeratorInstance.request = vx_req_aux_get_capture_devices_t
		vx_req_aux_get_capture_devices_t request = enumeratorInstance.request
		VivoxUnity.VxClient _client = this._client

		vx_req_base_t vx_req_base_t = vx_req_aux_get_capture_devices_t.op_Implicit(request) //(vx_req_aux_get_capture_devices_t t)
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(enumeratorInstance, {'<BeginRefresh>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.IAsyncResult iAsyncResult = _client.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		VivoxUnity.AsyncNoResult result = enumeratorInstance.result
		return result
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void EndRefresh(System.IAsyncResult result)

		if (result != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (result != 0)

		        if ( == 0)
		        endif
                
		        return
		    endif
            



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void OnEventMessageReceived(vx_evt_base_t eventMessage)

		vx_event_type type = eventMessage.type

		if (type == 41)
		    System.AsyncCallback asyncCallback = new System.AsyncCallback()

		    asyncCallback..ctor(this, {'<HandleDeviceHotSwap>b__42_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    if (constant9 == 0)
		    endif
            
		    VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass39_0 enumeratorInstance = new VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass39_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.<>4__this = this
		    VivoxUnity.AsyncNoResult asyncNoResult = new VivoxUnity.AsyncNoResult()

		    asyncNoResult..ctor()
		    asyncNoResult.<Callback>k__BackingField = asyncCallback
		    asyncNoResult.<CompletedSynchronously>k__BackingField = False
		    enumeratorInstance.result = asyncNoResult
		    vx_req_aux_get_capture_devices_t vx_req_aux_get_capture_devices_t = new vx_req_aux_get_capture_devices_t()

		    vx_req_aux_get_capture_devices_t..ctor()
		    enumeratorInstance.request = vx_req_aux_get_capture_devices_t
		    vx_req_aux_get_capture_devices_t request = enumeratorInstance.request
		    VivoxUnity.VxClient _client = this._client

		    vx_req_base_t vx_req_base_t = vx_req_aux_get_capture_devices_t.op_Implicit(request) //(vx_req_aux_get_capture_devices_t t)
		    System.AsyncCallback asyncCallback2 = new System.AsyncCallback()

		    asyncCallback2..ctor(enumeratorInstance, {'<BeginRefresh>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.IAsyncResult iAsyncResult = _client.BeginIssueRequest(vx_req_base_t, asyncCallback2) //(vx_req_base_t request, AsyncCallback callback)
		endif
        

		vx_event_type type2 = eventMessage.type

		if (type2 != 11)
            goto INSN_181963B34
        endif

		vx_evt_aux_audio_properties_t vx_evt_aux_audio_properties_t = vx_evt_base_t.op_Implicit(eventMessage) //(vx_evt_base_t t)

		if (constant29 != 0)
            goto INSN_181963A9C
        endif

		INSN_181963A9C:
		System.Runtime.InteropServices.HandleRef swigCPtr = vx_evt_aux_audio_properties_t.swigCPtr

		INSN_181963B34:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void HandleDeviceHotSwap(vx_evt_base_t eventMessage)
		System.AsyncCallback asyncCallback = new System.AsyncCallback()

		asyncCallback..ctor(this, {'<HandleDeviceHotSwap>b__42_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		if (constant7 == 0)
		endif
        
		VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass39_0 enumeratorInstance = new VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass39_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		VivoxUnity.AsyncNoResult asyncNoResult = new VivoxUnity.AsyncNoResult()

		asyncNoResult..ctor()
		asyncNoResult.<Callback>k__BackingField = asyncCallback
		asyncNoResult.<CompletedSynchronously>k__BackingField = False
		enumeratorInstance.result = asyncNoResult
		vx_req_aux_get_capture_devices_t vx_req_aux_get_capture_devices_t = new vx_req_aux_get_capture_devices_t()

		vx_req_aux_get_capture_devices_t..ctor()
		enumeratorInstance.request = vx_req_aux_get_capture_devices_t
		vx_req_aux_get_capture_devices_t request = enumeratorInstance.request
		VivoxUnity.VxClient _client = this._client

		vx_req_base_t vx_req_base_t = vx_req_aux_get_capture_devices_t.op_Implicit(request) //(vx_req_aux_get_capture_devices_t t)
		System.AsyncCallback asyncCallback2 = new System.AsyncCallback()

		asyncCallback2..ctor(enumeratorInstance, {'<BeginRefresh>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.IAsyncResult iAsyncResult = _client.BeginIssueRequest(vx_req_base_t, asyncCallback2) //(vx_req_base_t request, AsyncCallback callback)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void HandleDeviceAudioProperties(vx_evt_base_t eventMessage)

		vx_evt_aux_audio_properties_t vx_evt_aux_audio_properties_t = vx_evt_base_t.op_Implicit(eventMessage) //(vx_evt_base_t t)

		if (constant2 == 0)
		endif
        
		System.Runtime.InteropServices.HandleRef swigCPtr = vx_evt_aux_audio_properties_t.swigCPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void Clear()
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices = this._devices

		_devices.Clear()
		VivoxUnity.Private.AudioDevice _defaultSystemDevice = this._defaultSystemDevice
		this._activeDevice = _defaultSystemDevice
		this._muted = False
		this._audioGain = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices
	System.Void <HandleDeviceHotSwap>b__42_0(System.IAsyncResult result)
		ulong local3 = 0

		if (result != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local4 = 0

		    if (result != 0)

		        if ( == 0)
		        endif
                
		        ulong local5 = 0

		        VivoxUnity.VivoxDebug instance = VivoxUnity.VivoxDebug.Instance

		        System.String string = System.String.Format()

		        instance.VxExceptionMessage(string) //(String message)
		        ulong local10 = 0

		        VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		        if (instance2.throwInternalExcepetions != False)
                    goto INSN_181963C5A
                endif
		        return
		    endif
            

		    INSN_181963C5A:


