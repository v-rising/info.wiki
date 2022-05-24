Type: PresenceSubscription


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.PresenceSubscription
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_181972883
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_181972883:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.PresenceSubscription
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_181972923
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_181972923:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.PresenceSubscription
	VivoxUnity.AccountId get_Key()
		VivoxUnity.AccountId Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.PresenceSubscription
	System.Void UpdateLocation(System.String uriWithTag, VivoxUnity.PresenceStatus status, System.String message)
		System.Int32 local4 = status.value__
		VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IPresenceLocation,VivoxUnity.Private.PresenceLocation> _locations = this._locations

		System.Boolean boolean = _locations.ContainsKey(uriWithTag) //(TK key)

		if (boolean != False)
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IPresenceLocation,VivoxUnity.Private.PresenceLocation> _locations2 = this._locations

		    VivoxUnity.IPresenceLocation item = _locations2.Item

		    if (item == 0)
		    else
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local10 = 0

		        if (item == 0)
                    goto INSN_1819727D0
                endif
		    endif
            

		    item.set_CurrentPresence()

		    if (local4 != 0)
                goto INSN_1819727B7
            endif
		    VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IPresenceLocation,VivoxUnity.Private.PresenceLocation> _locations3 = this._locations

		    System.Boolean boolean2 = _locations3.Remove(uriWithTag) //(TK key)
		else

		    if (local4 != 0)
		        VivoxUnity.Private.PresenceLocation presenceLocation = new VivoxUnity.Private.PresenceLocation()

		        presenceLocation..ctor()
		        presenceLocation.<Key>k__BackingField = uriWithTag
		        ulong local18 = 0
		        presenceLocation._currentPresence = local18
		        presenceLocation._currentPresence.Message = local18

		        presenceLocation.set_CurrentPresence()
		        presenceLocation.<Subscription>k__BackingField = this
		        VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IPresenceLocation,VivoxUnity.Private.PresenceLocation> _locations4 = this._locations
		        System.String Key = presenceLocation.<Key>k__BackingField

		        _locations4.set_Item(Key, presenceLocation) //(TK key, TI value)
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_1819727D0:


