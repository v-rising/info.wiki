Type: <>c__DisplayClass39_0


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass39_0
	System.Void .ctor()

		base.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass39_0
	System.Void <BeginRefresh>b__0(System.IAsyncResult ar)
		. = 18446744073709551614

		if (constant1 == 0)
		endif
        
		VivoxUnity.Private.AudioInputDevices <>4__this = this.<>4__this
		VivoxUnity.VxClient _client = <>4__this._client

		vx_resp_base_t vx_resp_base_t = _client.EndIssueRequest(ar) //(IAsyncResult result)
		System.Runtime.InteropServices.HandleRef swigCPtr = vx_resp_base_t.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_base_t_as_vx_resp_aux_get_capture_devices(swigCPtr) //(HandleRef jarg1)
		ulong local11 = 0

		System.Boolean boolean = intPtr.Equals(local11) //(Object obj)

		if (boolean == False)
            goto INSN_1855E9D3C
        endif

		INSN_1855E9D3C:
		vx_resp_aux_get_capture_devices_t vx_resp_aux_get_capture_devices_t = new vx_resp_aux_get_capture_devices_t()

		vx_resp_aux_get_capture_devices_t..ctor()
		vx_resp_aux_get_capture_devices_t.swigCMemOwn = False
		ulong local16 = 0

		[instruction error - managed method being called is null]
		vx_resp_aux_get_capture_devices_t.swigCPtr = local16
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> readWriteDictionary = new VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice>()

		readWriteDictionary..ctor()
		ulong local20 = 0
		System.Runtime.InteropServices.HandleRef swigCPtr2 = vx_resp_aux_get_capture_devices_t.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_resp_aux_get_capture_devices_t_count_get(swigCPtr2) //(HandleRef jarg1)
		VivoxUnity.Private.AudioInputDevices <>4__this2 = this.<>4__this
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices = <>4__this2._devices

		System.Int32 count = _devices.Count
		System.Int64 local27 = 1
		ulong local28 = 0
		VivoxUnity.Private.AudioInputDevices <>4__this3 = this.<>4__this
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices2 = <>4__this3._devices

		System.Int32 count2 = _devices2.Count
		VivoxUnity.Private.AudioInputDevices <>4__this4 = this.<>4__this

		if (local28 >= count2)
            goto INSN_1855E9EF8
        endif
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices3 = <>4__this4._devices

		System.Collections.Generic.ICollection`1<System.String> keys = _devices3.Keys

		System.String string = System.Linq.Enumerable.ElementAt<System.String>(keys, local28) //(IEnumerable`1 source, Int32 index)
		VivoxUnity.Private.AudioInputDevices <>4__this5 = this.<>4__this
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices4 = <>4__this5._devices

		VivoxUnity.IAudioDevice iAudioDevice = System.Linq.Enumerable.ElementAt<VivoxUnity.IAudioDevice>(_devices4, local28) //(IEnumerable`1 source, Int32 index)

		readWriteDictionary.set_Item(string, iAudioDevice) //(TK key, TI value)
		local28 += 1

		INSN_1855E9EF8:
		  = iAudioDevice.

		readWriteDictionary.Clear()
		ulong local39 = 0
		System.Runtime.InteropServices.HandleRef swigCPtr3 = vx_resp_aux_get_capture_devices_t.swigCPtr

		System.Int32 int322 = VivoxCoreInstancePINVOKE.vx_resp_aux_get_capture_devices_t_count_get(swigCPtr3) //(HandleRef jarg1)

		if (local39 < int322)
		    System.Runtime.InteropServices.HandleRef swigCPtr4 = vx_resp_aux_get_capture_devices_t.swigCPtr

		    System.IntPtr intPtr2 = VivoxCoreInstancePINVOKE.vx_resp_aux_get_capture_devices_t_capture_devices_get(swigCPtr4) //(HandleRef jarg1)
		    ulong local47 = 0

		    System.Boolean boolean2 = intPtr2.Equals(local47) //(Object obj)

		    if (boolean2 != False)
		    else
		        SWIGTYPE_p_p_vx_device sWIGTYPE_p_p_vx_device = new SWIGTYPE_p_p_vx_device()
		        ulong local52 = 0

		        sWIGTYPE_p_p_vx_device..ctor(intPtr2, local52) //(IntPtr cPtr, Boolean futureUse)
		    endif
            

		    vx_device_t device = VivoxCoreInstance.get_device(local39, sWIGTYPE_p_p_vx_device) //(Int32 idx, SWIGTYPE_p_p_vx_device devices)

		    System.String device2 = device.device

		    System.String display_name = device.display_name
		    VivoxUnity.Private.AudioDevice audioDevice = new VivoxUnity.Private.AudioDevice()

		    audioDevice..ctor()
		    audioDevice.<Key>k__BackingField = device2
		    audioDevice.<Name>k__BackingField = display_name

		    System.Boolean boolean3 = System.Linq.Enumerable.Contains<VivoxUnity.IAudioDevice>(readWriteDictionary, audioDevice) //(IEnumerable`1 source, TSource value)

		    if (boolean3 == False)
                goto INSN_1855EA10E
            endif

		    VivoxUnity.IAudioDevice item = readWriteDictionary.Item

		    [instruction error - managed method being called is null]

		    if (constant103 != 0)
                goto INSN_1855EA11A
            endif

		    INSN_1855EA10E:
		    System.Int64 local63 = 1

		    INSN_1855EA11A:
		    VivoxUnity.Private.AudioInputDevices <>4__this6 = this.<>4__this
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices5 = <>4__this6._devices

		    _devices5.set_Item(device2, audioDevice) //(TK key, TI value)
		    local39 += 1
		endwhile
        
		goto INSN_1855EA5E1
        

		if (local63 == 0)
            goto INSN_1855EA1A2
        endif
		VivoxUnity.Private.AudioInputDevices <>4__this7 = this.<>4__this
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = <>4__this7.PropertyChanged

		if (propertyChanged == 0)
            goto INSN_1855EA1A2
        endif
		System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		propertyChangedEventArgs..ctor("AvailableDevices") //(String propertyName)

		propertyChanged.Invoke(<>4__this7, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)

		INSN_1855EA1A2:

		readWriteDictionary.Clear()
		VivoxUnity.Private.AudioDevice audioDevice2 = new VivoxUnity.Private.AudioDevice()

		audioDevice2..ctor()

		vx_device_t default_capture_device = vx_resp_aux_get_capture_devices_t.default_capture_device

		System.String device3 = default_capture_device.device
		audioDevice2.<Key>k__BackingField = device3

		vx_device_t default_capture_device2 = vx_resp_aux_get_capture_devices_t.default_capture_device

		System.String display_name2 = default_capture_device2.display_name
		audioDevice2.<Name>k__BackingField = display_name2
		VivoxUnity.Private.AudioInputDevices <>4__this8 = this.<>4__this
		VivoxUnity.Private.AudioDevice audioDevice3 = new VivoxUnity.Private.AudioDevice()

		audioDevice3..ctor()

		vx_device_t default_communication_capture_device = vx_resp_aux_get_capture_devices_t.default_communication_capture_device

		System.String device4 = default_communication_capture_device.device
		audioDevice3.<Key>k__BackingField = device4

		vx_device_t default_communication_capture_device2 = vx_resp_aux_get_capture_devices_t.default_communication_capture_device

		System.String display_name3 = default_communication_capture_device2.display_name
		audioDevice3.<Name>k__BackingField = display_name3
		<>4__this8._currentCommunicationDevice = audioDevice3
		VivoxUnity.Private.AudioDevice audioDevice4 = new VivoxUnity.Private.AudioDevice()

		audioDevice4..ctor()

		vx_device_t effective_capture_device = vx_resp_aux_get_capture_devices_t.effective_capture_device

		System.String device5 = effective_capture_device.device
		audioDevice4.<Key>k__BackingField = device5

		vx_device_t effective_capture_device2 = vx_resp_aux_get_capture_devices_t.effective_capture_device

		System.String display_name4 = effective_capture_device2.display_name
		audioDevice4.<Name>k__BackingField = display_name4
		VivoxUnity.Private.AudioInputDevices <>4__this9 = this.<>4__this

		[instruction error - managed method being called is null]

		if (constant136 != 0)
            goto INSN_1855EA3D0
        endif
		VivoxUnity.Private.AudioInputDevices <>4__this10 = this.<>4__this
		<>4__this10._effectiveDevice = audioDevice4
		VivoxUnity.Private.AudioInputDevices <>4__this11 = this.<>4__this
		System.ComponentModel.PropertyChangedEventHandler propertyChanged2 = <>4__this11.PropertyChanged

		if (propertyChanged2 == 0)
            goto INSN_1855EA3D0
        endif
		System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs2 = new System.ComponentModel.PropertyChangedEventArgs()

		propertyChangedEventArgs2..ctor("EffectiveDevice") //(String propertyName)

		propertyChanged2.Invoke(<>4__this11, propertyChangedEventArgs2) //(Object sender, PropertyChangedEventArgs e)

		INSN_1855EA3D0:
		VivoxUnity.Private.AudioInputDevices <>4__this12 = this.<>4__this

		[instruction error - managed method being called is null]

		if (constant145 != 0)
            goto INSN_1855EA45C
        endif
		VivoxUnity.Private.AudioInputDevices <>4__this13 = this.<>4__this
		<>4__this13._currentSystemDevice = audioDevice2
		VivoxUnity.Private.AudioInputDevices <>4__this14 = this.<>4__this
		System.ComponentModel.PropertyChangedEventHandler propertyChanged3 = <>4__this14.PropertyChanged

		if (propertyChanged3 == 0)
            goto INSN_1855EA45C
        endif
		System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs3 = new System.ComponentModel.PropertyChangedEventArgs()

		propertyChangedEventArgs3..ctor("SystemDevice") //(String propertyName)

		propertyChanged3.Invoke(<>4__this14, propertyChangedEventArgs3) //(Object sender, PropertyChangedEventArgs e)

		INSN_1855EA45C:
		VivoxUnity.AsyncNoResult result = this.result

		result.SetComplete()
		ulong local120 = 0

		VivoxUnity.VivoxDebug instance = VivoxUnity.VivoxDebug.Instance

		System.Type type = local120.GetType()

		System.String name = type.Name

		System.String string2 = System.String.Format("{0} failed: {1}", name, propertyChangedEventArgs2) //(String format, Object arg0, Object arg1)

		instance.VxExceptionMessage(string2) //(String message)

		instance.SetComplete()
		ulong local129 = 0

		VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		if (instance2.throwInternalExcepetions != False)
            goto INSN_1855EA619
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1855EA5E1:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1855EA619:


