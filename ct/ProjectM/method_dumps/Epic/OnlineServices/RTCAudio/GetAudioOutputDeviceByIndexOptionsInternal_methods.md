Type: GetAudioOutputDeviceByIndexOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.GetAudioOutputDeviceByIndexOptionsInternal
	System.Void set_DeviceInfoIndex(System.UInt32 value)
		this.m_DeviceInfoIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.GetAudioOutputDeviceByIndexOptionsInternal
	System.Void Set(Epic.OnlineServices.RTCAudio.GetAudioOutputDeviceByIndexOptions other)

		if (other != 0)
		    System.UInt32 DeviceInfoIndex = other.<DeviceInfoIndex>k__BackingField
		    this.m_DeviceInfoIndex = DeviceInfoIndex
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.GetAudioOutputDeviceByIndexOptionsInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other == 0)
            goto INSN_18226F5DA
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local2 = 0

		if (other == 0)
            goto INSN_18226F5DA
        endif
		  = other.
		this.m_DeviceInfoIndex = other

		INSN_18226F5DA:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.GetAudioOutputDeviceByIndexOptionsInternal
	System.Void Dispose()


