Type: RandomHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomHelper
	static Unity.Mathematics.Random Create()
		ulong local0 = 0

		System.UInt32 seed = ProjectM.RandomHelper.GetSeed()

		if (seed == 0)
		    ulong local2 = 0

		    System.UInt32 seed2 = ProjectM.RandomHelper.GetSeed()

		    if (seed2 != 0)
		    endif
            
		    seed += 62
		    System.Int64 local4 = seed * 0x27D4EB2D
		    return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomHelper
	static System.UInt32 GetSeed()
		ulong local1 = 0

		System.DateTime now = System.DateTime.Now

		[instruction error - managed method being called is null]
		  = .
		//Looks like there should be an integer division here but the divisor couldn't be resolved.
		 += 1
		. = 
		local5 += local5
		local5 += 
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomHelper
	static System.Void .cctor()


