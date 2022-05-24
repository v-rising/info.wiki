Type: AudioDevice


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioDevice
	System.String get_Name()
		System.String Name = this.<Name>k__BackingField
		return Name



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioDevice
	System.Void set_Name(System.String value)
		this.<Name>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioDevice
	System.String get_Key()
		System.String Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioDevice
	System.Void set_Key(System.String value)
		this.<Key>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioDevice
	System.Boolean Equals(System.Object obj)

		System.Type type = base.GetType()

		System.Type type2 = obj.GetType()

		System.Boolean boolean = System.Type.op_Inequality(type, type2) //(Type left, Type right)

		if (boolean == False)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local8 = 0

		    if (obj == 0)
                goto INSN_18348478C
            endif
		      = obj.
		    System.String Name = this.<Name>k__BackingField

		    [instruction error - managed method being called is null]

		    if (local8 != 0)
		          = obj.
		        System.String Key = this.<Key>k__BackingField

		        [instruction error - managed method being called is null]
		        return local8
		    endif
            
		    ulong local14 = 0
		    return local14

		    INSN_18348478C:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioDevice
	System.Boolean Equals(VivoxUnity.Private.AudioDevice other)
		System.String Name = other.<Name>k__BackingField
		System.String Name2 = this.<Name>k__BackingField

		System.Boolean boolean = System.String.Equals(Name2, Name) //(String a, String b)

		if (boolean == False)
		    return boolean
		endif
        
		System.String Key = other.<Key>k__BackingField
		System.String Key2 = this.<Key>k__BackingField

		System.Boolean boolean2 = System.String.Equals(Key2, Key) //(String a, String b)
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioDevice
	System.Int32 GetHashCode()
		ulong local1 = 0
		System.String Name = this.<Name>k__BackingField

		if (Name != 0)

		    System.Int32 hashCode = Name.GetHashCode()
		else
		endif
        
		System.String Key = this.<Key>k__BackingField

		if (Key == 0)
            goto INSN_18348484E
        endif

		System.Int32 hashCode2 = Key.GetHashCode()

		INSN_18348484E:
		System.Int64 local6 = local1 * 397
		return local6



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioDevice
	System.Void add_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Combine(propertyChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_183484903
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_183484903:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioDevice
	System.Void remove_PropertyChanged(System.ComponentModel.PropertyChangedEventHandler value)
		System.ComponentModel.PropertyChangedEventHandler propertyChanged = this.PropertyChanged

		System.Delegate delegate = System.Delegate.Remove(propertyChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1834849A3
            endif
		endif
        

		if (delegate == propertyChanged)
		    return

		    INSN_1834849A3:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioDevice
	System.Void .ctor()

		base..ctor()
		return


