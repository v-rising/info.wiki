Type: PresenceLocation


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.PresenceLocation
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183493E53
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_183493E53:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.PresenceLocation
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183493EF3
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_183493EF3:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.PresenceLocation
	System.Void .ctor(System.String key)

		base..ctor()
		this.<Key>k__BackingField = key
		ulong local3 = 0
		this._currentPresence = local3
		this._currentPresence.Message = local3
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.PresenceLocation
	System.String get_Key()
		System.String Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.PresenceLocation
	System.Void set_CurrentPresence(VivoxUnity.Presence value)

		System.Boolean boolean = .Equals("CurrentPresence") //(Object obj)

		if (boolean == False)
		    this._currentPresence = constant11
		    System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		    if (propertyChanged != 0)
		        System.ComponentModel.PropertyChangedEventArgs propertyChangedEventArgs = new System.ComponentModel.PropertyChangedEventArgs()

		        propertyChangedEventArgs..ctor("CurrentPresence") //(String propertyName)

		        propertyChanged.Invoke(this, propertyChangedEventArgs) //(Object sender, PropertyChangedEventArgs e)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.PresenceLocation
	System.Void set_Subscription(VivoxUnity.IPresenceSubscription value)
		this.<Subscription>k__BackingField = value


