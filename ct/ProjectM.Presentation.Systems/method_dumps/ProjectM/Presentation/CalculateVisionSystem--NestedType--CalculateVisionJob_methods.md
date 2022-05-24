Type: CalculateVisionJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem/CalculateVisionJob
	System.Void Execute()
		ulong local1 = 0

		if (this.IsFlying == local1)
		    System.Int64 local2 = 128
		    ulong local3 = 0

		    ..ctor(0.5, local2, local2) //(Single cellSize, Int32 gridSizeX, Int32 gridSizeY)
		    Unity.Mathematics.float2 local4 = this.EyePositionInTextureSpace
		    System.Single local5 = this.EyePositionInTextureSpace.y
		    System.Single local6 = this.VisionRadiusSq
		    Unity.Collections.NativeArray`1<System.Byte> local7 = this.TextureArray
		    ulong local8 = 0
		    System.Int64 local9 = 256
		    ulong local10 = 0
		    local7.m_Buffer = local3
		    local7.m_Length = local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CalculateVisionSystem/CalculateVisionJob
	Unity.Mathematics.float2 RotatePointAroundPivot(Unity.Mathematics.float2 point, Unity.Mathematics.float2 pivot, System.Single angle)
		return Math


