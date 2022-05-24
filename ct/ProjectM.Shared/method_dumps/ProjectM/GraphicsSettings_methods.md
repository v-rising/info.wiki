Type: GraphicsSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettings
	System.Boolean Equals(ProjectM.GraphicsSettings other)

		if (other != 0)

		    if (this != other)
		        Unity.Mathematics.int2 resolution = other.Resolution

		        if (this.Resolution != resolution)
                    goto INSN_1833C5389
                endif

		        if ( != resolution)
                    goto INSN_1833C5389
                endif
		        System.Single dynamicResolutionQuality = other.DynamicResolutionQuality

		        System.Boolean boolean = .Equals(dynamicResolutionQuality) //(Single obj)

		        if (boolean == False)
                    goto INSN_1833C5389
                endif
		        System.Single screenShakeAmplitude = other.ScreenShakeAmplitude

		        System.Boolean boolean2 = .Equals(screenShakeAmplitude) //(Single obj)

		        if (boolean2 == False)
                    goto INSN_1833C5389
                endif
		        System.Single brightness = other.Brightness

		        System.Boolean boolean3 = .Equals(brightness) //(Single obj)

		        if (boolean3 == False)
                    goto INSN_1833C5389
                endif
		        System.Single fsrSharpness = other.FsrSharpness

		        System.Boolean boolean4 = .Equals(fsrSharpness) //(Single obj)

		        if (boolean4 == False)
                    goto INSN_1833C5389
                endif
		        System.Byte fsrQualityMode = other.FsrQualityMode

		        if (this.FsrQualityMode != fsrQualityMode)
                    goto INSN_1833C5389
                endif
		        System.Byte clothUpdateRate = other.ClothUpdateRate

		        if (this.ClothUpdateRate != clothUpdateRate)
                    goto INSN_1833C5389
                endif
		        System.Byte clothQuality = other.ClothQuality

		        if (this.ClothQuality != clothQuality)
                    goto INSN_1833C5389
                endif
		        System.Byte antiAliasing = other.AntiAliasing

		        if (this.AntiAliasing != antiAliasing)
                    goto INSN_1833C5389
                endif
		        System.Byte shadowQuality = other.ShadowQuality

		        if (this.ShadowQuality != shadowQuality)
                    goto INSN_1833C5389
                endif
		        System.Byte ambientOcclusionQuality = other.AmbientOcclusionQuality

		        if (this.AmbientOcclusionQuality != ambientOcclusionQuality)
                    goto INSN_1833C5389
                endif
		        System.Byte bloomQuality = other.BloomQuality

		        if (this.BloomQuality != bloomQuality)
                    goto INSN_1833C5389
                endif
		        System.Byte volumetricsQuality = other.VolumetricsQuality

		        if (this.VolumetricsQuality != volumetricsQuality)
                    goto INSN_1833C5389
                endif
		        System.Byte windowMode = other.WindowMode

		        if (this.WindowMode != windowMode)
                    goto INSN_1833C5389
                endif
		        System.Byte currentPresetMode = other.CurrentPresetMode

		        if (this.CurrentPresetMode != currentPresetMode)
                    goto INSN_1833C5389
                endif
		        System.Boolean verticalSync = other.VerticalSync

		        if (this.VerticalSync != verticalSync)
                    goto INSN_1833C5389
                endif
		        System.Boolean motionBlur = other.MotionBlur

		        if (this.MotionBlur != motionBlur)
                    goto INSN_1833C5389
                endif
		        System.Boolean depthOfField = other.DepthOfField

		        if (this.DepthOfField != depthOfField)
                    goto INSN_1833C5389
                endif
		        System.Boolean highQualityVegetation = other.HighQualityVegetation

		        if (this.HighQualityVegetation != highQualityVegetation)
                    goto INSN_1833C5389
                endif
		        System.Boolean lowQualityAtmosphere = other.LowQualityAtmosphere

		        if (this.LowQualityAtmosphere != lowQualityAtmosphere)
                    goto INSN_1833C5389
                endif
		        System.Boolean bloodEffectsEnabled = other.BloodEffectsEnabled
		        System.Boolean local31 = this.BloodEffectsEnabled == bloodEffectsEnabled
		        return local31
		    endif
            
		    System.Int64 local32 = 1
		    return local32
		endif
        
		ulong local33 = 0
		return local33



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettings
	System.Boolean Equals(System.Object obj)

		System.Type type = obj.GetType()

		System.Type type2 = base.GetType()

		System.Boolean boolean = System.Type.op_Inequality(type, type2) //(Type left, Type right)

		if (boolean == False)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local8 = 0

		    if (obj == 0)
                goto INSN_1833C5215
            endif

		    System.Boolean boolean2 = this.Equals()
		    return boolean2
		    return True
		endif
        
		ulong local12 = 0
		return local12

		INSN_1833C5215:



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettings
	System.Int32 GetHashCode()
		Unity.Mathematics.int2 resolution = this.Resolution

		System.Int32 hashCode = .GetHashCode()

		System.Int32 hashCode2 = .GetHashCode()

		System.Int32 hashCode3 = .GetHashCode()

		System.Int32 hashCode4 = .GetHashCode()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.Int32 hashCode5 = .GetHashCode()

		System.Int32 hashCode6 = .GetHashCode()

		System.Int32 hashCode7 = .GetHashCode()

		System.Int32 hashCode8 = .GetHashCode()

		System.Int32 hashCode9 = .GetHashCode()
		 += 55

		System.Int32 hashCode10 = .GetHashCode()
		System.UInt64 local34 = local3 * resolution
		System.Int64 local35 = resolution * 0x407AEF4B
		System.Int64 local36 = local34 * 397
		local36 += 1705831731
		local35 += local36
		System.Int64 local37 = local35 * 397
		System.Int64 local38 = local37 * 397
		System.Int64 local39 = local38 * 397
		System.Int64 local40 = local39 * 397
		System.Int64 local41 = local40 * 397
		System.Int64 local42 = local41 * 397
		System.Int64 local43 = local42 * 397
		System.Int64 local44 = local43 * 397
		System.Int64 local45 = local44 * 397
		System.Int64 local46 = local45 * 397
		System.Int64 local47 = local46 * 397
		System.Int64 local48 = local47 * 397
		System.Int64 local49 = local48 * 397
		System.Int64 local50 = local49 * 397
		System.Int64 local51 = local50 * 397
		System.Int64 local52 = local51 * 397
		System.Int64 local53 = local52 * 397
		System.Int64 local54 = local53 * 397
		System.Int64 local55 = local54 * 397
		return local55



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettings
	System.Void .ctor()
		this.DynamicResolutionQuality = 1
		this.ScreenShakeAmplitude = 1
		this.Brightness = 2.2
		this.FsrSharpness = 1
		this.FsrQualityMode = 257
		this.AntiAliasing = 2
		this.WindowMode = 1
		this.VerticalSync = True
		this.BloodEffectsEnabled = True

		base..ctor()
		return


