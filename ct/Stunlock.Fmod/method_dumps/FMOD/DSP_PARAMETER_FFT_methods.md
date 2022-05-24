Type: DSP_PARAMETER_FFT


	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PARAMETER_FFT
	System.Single[][] get_spectrum()
		System.Int32 numchannels = this.numchannels
		System.Single[][] local2 = new System.Single[][numchannels]
		ulong local3 = 0

		if (this.numchannels > local3)
		    System.Single[] local4 = new System.Single[0]

		    if (local4 != 0)

		        if (local4 == 0)
                    goto INSN_182FE88F3
                endif
		    endif
            
		    System.IntPtr[] spectrum_internal = this.spectrum_internal
		    System.IntPtr intPtr = spectrum_internal[local3]

		    System.Runtime.InteropServices.Marshal.Copy()
		    local3 += 1
		endif
        
		return local2
		throw new System.NullReferenceException()

		INSN_182FE88F3:



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PARAMETER_FFT
	System.Void getSpectrum(System.Single[][]& buffer)
		System.Int32 numchannels = this.numchannels
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local3 = 0

		System.Int32 int32 = System.Math.Min()
		ulong local5 = 0
		numchannels = int32

		if (int32 > 0)
		     += 32

		    this.getSpectrum(local5, local3) //(Int32 channel, Single[]& buffer)
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: FMOD.DSP_PARAMETER_FFT
	System.Void getSpectrum(System.Int32 channel, System.Single[]& buffer)
		//UNKNOWN CLASS OFFSET READ HERE

		System.Int32 int32 = System.Math.Min()
		System.IntPtr[] spectrum_internal = this.spectrum_internal
		System.IntPtr intPtr = spectrum_internal[channel]

		System.Runtime.InteropServices.Marshal.Copy()
		return
		throw new System.NullReferenceException()


