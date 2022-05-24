Type: <PrivateImplementationDetails>


	Generated Pseudocode:

	Declaring Type: <PrivateImplementationDetails>
	static System.UInt32 ComputeStringHash(System.String s)
		ulong local1 = 0

		if (s != 0)

		    while (local1 < s.m_stringLength)

		        System.Char chars = s.Chars
		        System.Int64 local4 = chars * 0x1000193
		        local1 += 1
		    endwhile
            
		endif
        
		return local1


