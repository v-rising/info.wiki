Type: QuatInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Single get_w()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Void set_w(System.Single value)
		this.m_w = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Single get_x()
		System.Single single = this.m_x
		return single



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Void set_x(System.Single value)
		this.m_x = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Single get_y()
		System.Single single = this.m_y
		return single



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Void set_y(System.Single value)
		this.m_y = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Single get_z()
		System.Single single = this.m_z
		return single



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Void set_z(System.Single value)
		this.m_z = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Void Set(Epic.OnlineServices.AntiCheatCommon.Quat other)

		if (other != 0)
		    System.Single w = other.<w>k__BackingField
		    this.m_w = w
		    System.Single x = other.<x>k__BackingField
		    this.m_x = x
		    System.Single y = other.<y>k__BackingField
		    this.m_y = y
		    System.Single z = other.<z>k__BackingField
		    this.m_z = z
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.
		        this.m_w = local2
		          = other.
		        this.m_x = local2
		          = other.
		        this.m_y = local2
		          = other.
		        this.m_z = local2
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
	System.Void Dispose()


