Type: MapMakerDefinition


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	UnityEngine.RenderTexture CreateRenderTexture(System.Int32 width, System.Int32 height, System.Collections.Generic.List`1<UnityEngine.RenderTexture> renderTextures)
		UnityEngine.RenderTexture renderTexture = new UnityEngine.RenderTexture()
		ulong local6 = 0

		renderTexture..ctor()

		renderTexture.enableRandomWrite = True

		System.Boolean boolean = renderTexture.Create()

		renderTextures.Add(renderTexture) //(T item)
		return renderTexture
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	System.Void Create(UnityEngine.Texture2D& outputTexture)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	System.Void CreateBiomeGradientArray(System.Int32 gradientWidth, System.Int32 gradientHeight, UnityEngine.Texture2DArray& biomeGradients)
		BakedBiomePolygonAsset bakedPolygonData = this.BakedPolygonData
		System.Collections.Generic.List`1<ProjectM.MapBiome> biomes = bakedPolygonData.Biomes
		UnityEngine.Texture2DArray texture2DArray = new UnityEngine.Texture2DArray()

		texture2DArray..ctor()
		biomeGradients. = texture2DArray
		BakedBiomePolygonAsset bakedPolygonData2 = this.BakedPolygonData
		ulong local13 = 0
		ulong local14 = 0
		System.Int32 32 = 32
		System.Collections.Generic.List`1<ProjectM.MapBiome> biomes2 = bakedPolygonData2.Biomes

		if (local13 < )
		    System.Collections.Generic.List`1<ProjectM.MapBiome> biomes3 = bakedPolygonData2.Biomes
		    ulong local17 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = biomes3._items
		     local19 = _items[]
		      = .
		    //UNKNOWN CLASS OFFSET READ HERE
		    T local20 = _items[46]
		    UnityEngine.Color[] local21 = new UnityEngine.Color[_items]
		    ulong local22 = 0
		    System.Int32 length = local21.Length

		    if (local22 < length)

		        UnityEngine.Color color = .Evaluate()
		        local22 += 2
		        local22 += local22
		        local22 += 1
		        local21.r = constant22
		    endwhile
            
		    goto INSN_181107E06
            

		    .SetPixels(local21, local14) //(Color[] colors, Int32 arrayElement)
		    BakedBiomePolygonAsset bakedPolygonData3 = this.BakedPolygonData
		    local14 += 1
		     += 8
		endif
        

		.Apply()
		return

		INSN_181107E06:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	System.Void CreateBiomeBuffers(UnityEngine.ComputeBuffer& biomeBuffer, UnityEngine.ComputeBuffer& biomeIndexBuffer, UnityEngine.ComputeBuffer& oceanColorBuffer)
		BakedBiomePolygonAsset bakedPolygonData = this.BakedPolygonData
		System.Collections.Generic.List`1<ProjectM.MapBiome> biomes = bakedPolygonData.Biomes
		System.Int32 _size = biomes._size
		ProjectM.Terrain.MapMaker.MapMakerDefinition/Biome[] local7 = new ProjectM.Terrain.MapMaker.MapMakerDefinition/Biome[_size]
		BakedBiomePolygonAsset bakedPolygonData2 = this.BakedPolygonData
		ulong local9 = 0
		System.Int64 local10 = 32
		System.Collections.Generic.List`1<ProjectM.MapBiome> biomes2 = bakedPolygonData2.Biomes

		if (local9 < )
		    System.Collections.Generic.List`1<ProjectM.MapBiome> biomes3 = bakedPolygonData2.Biomes
		    ulong local13 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = biomes3._items
		     local15 = _items[local10]
		      = .

		    [instruction error - managed method being called is null]
		      = .

		    [instruction error - managed method being called is null]
		      = .

		    [instruction error - managed method being called is null]
		      = .

		    [instruction error - managed method being called is null]
		    local10 += 8
		    System.Int64 local26 = local9 * 68
		    local26. = local18
		    local26. = local21
		    local26. = local24
		    local26. = constant33
		    local26. = local9
		    local9 += 1
		    BakedBiomePolygonAsset bakedPolygonData3 = this.BakedPolygonData
		endif
        
		System.Collections.Generic.List`1<UnityEngine.Color> oceanColors = bakedPolygonData2.OceanColors
		System.Int32 _size2 = oceanColors._size
		Unity.Mathematics.float4[] local30 = new Unity.Mathematics.float4[_size2]
		BakedBiomePolygonAsset bakedPolygonData4 = this.BakedPolygonData
		System.Collections.Generic.List`1<UnityEngine.Color> oceanColors2 = bakedPolygonData4.OceanColors

		if (local9 >= )
            goto INSN_181107A0A
        endif
		System.Collections.Generic.List`1<UnityEngine.Color> oceanColors3 = bakedPolygonData4.OceanColors
		ulong local34 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		[instruction error - managed method being called is null]
		local10 += 16
		local9 += 2
		local9 += 1
		local9 += local9
		local30.x = constant46
		BakedBiomePolygonAsset bakedPolygonData5 = this.BakedPolygonData

		if (bakedPolygonData5 != 0)
            goto INSN_181107970
        endif

		INSN_181107A0A:
		System.Collections.Generic.List`1<UnityEngine.Color> oceanColors4 = bakedPolygonData5.OceanColors
		System.Int32 _size3 = oceanColors4._size

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Mathematics.float4>()
		UnityEngine.ComputeBuffer computeBuffer = new UnityEngine.ComputeBuffer()

		computeBuffer..ctor(_size3, int32) //(Int32 count, Int32 stride)

		.SetData(local30) //(Array data)
		BakedBiomePolygonAsset bakedPolygonData6 = this.BakedPolygonData
		System.Collections.Generic.List`1<ProjectM.MapBiome> biomes4 = bakedPolygonData6.Biomes
		System.Int32 _size4 = biomes4._size

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.Terrain.MapMaker.MapMakerDefinition/Biome>()
		UnityEngine.ComputeBuffer computeBuffer2 = new UnityEngine.ComputeBuffer()

		computeBuffer2..ctor(_size4, int322) //(Int32 count, Int32 stride)

		.SetData(local7) //(Array data)
		BakedBiomePolygonAsset bakedPolygonData7 = this.BakedPolygonData
		System.Collections.Generic.List`1<System.Int32> biomeIndices = bakedPolygonData7.BiomeIndices
		System.Int32 _size5 = biomeIndices._size
		UnityEngine.ComputeBuffer computeBuffer3 = new UnityEngine.ComputeBuffer()
		System.Int32 4 = 4

		computeBuffer3..ctor(_size5, 4) //(Int32 count, Int32 stride)
		BakedBiomePolygonAsset bakedPolygonData8 = this.BakedPolygonData
		System.Collections.Generic.List`1<System.Int32> biomeIndices2 = bakedPolygonData8.BiomeIndices

		System.Int32[] int32Array = biomeIndices2.ToArray()

		.SetData(int32Array) //(Array data)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	System.Void PerformBlur(UnityEngine.Texture input, UnityEngine.RenderTexture output, System.Single directions, System.Single quality, System.Single size, Unity.Mathematics.int2 textureDimensions)
		UnityEngine.ComputeShader shader = this.Shader

		System.Int32 int32 = shader.FindKernel("Blur") //(String name)
		UnityEngine.ComputeShader shader2 = this.Shader

		shader2.SetFloat("Blur_Directions", directions) //(String name, Single val)
		UnityEngine.ComputeShader shader3 = this.Shader

		shader3.SetFloat()
		UnityEngine.ComputeShader shader4 = this.Shader

		shader4.SetFloat()
		UnityEngine.ComputeShader shader5 = this.Shader

		shader5.SetInt()
		UnityEngine.ComputeShader shader6 = this.Shader

		shader6.SetInt()
		UnityEngine.ComputeShader shader7 = this.Shader

		shader7.SetTexture(int32, "Blur_InputTexture", input) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader shader8 = this.Shader

		shader8.SetTexture(int32, "Blur_Result", output) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader shader9 = this.Shader

		System.Int32 width = input.width

		System.Int32 height = input.height

		shader9.Dispatch(int32, width, height, local23) //(Int32 kernelIndex, Int32 threadGroupsX, Int32 threadGroupsY, Int32 threadGroupsZ)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	System.Void End(UnityEngine.RenderTexture inputRenderTexture, System.Collections.Generic.List`1<UnityEngine.RenderTexture> renderTextures, System.Boolean linear, UnityEngine.Texture2D& outputTexture)
		ulong local6 = 0
		ulong local7 = 0

		System.Int32 width = inputRenderTexture.width

		System.Int32 height = inputRenderTexture.height
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor(width, height, 4, local7, linear) //(Int32 width, Int32 height, TextureFormat textureFormat, Boolean mipChain, Boolean linear)

		[instruction error - managed method being called is null]

		System.String name = base.name

		System.String string = System.String.Concat(name, "_Texture") //(String str0, String str1)

		texture2D.name = string

		System.Int32 width2 = inputRenderTexture.width

		System.Int32 height2 = inputRenderTexture.height
		ulong local19 = 0

		[instruction error - managed method being called is null]
		ulong local22 = 0
		ulong local23 = 0

		texture2D.ReadPixels(local19, local23, local22) //(Rect source, Int32 destX, Int32 destY)

		texture2D.Apply()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    local6.DiscardContents()
		endif
        

		.Dispose()

		if (local29 != 0)
            goto INSN_1811090D2
        endif
		return
		throw new System.NullReferenceException()

		INSN_1811090D2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	System.Void CreateZonesTexture(UnityEngine.Texture2D& outputTexture, System.Byte[]& finalZoneIds)
		ProjectM.Terrain.MapMaker.MapMakerDefinition/ZoneArray zones = this.Zones
		ulong local4 = 0

		System.Int32 length = zones.Length
		UnityEngine.Color32[] local6 = new UnityEngine.Color32[length]
		ProjectM.Terrain.MapMaker.MapMakerDefinition/ZoneArray zones2 = this.Zones

		System.Int32 length2 = zones2.Length

		if (local4 < length2)
		    ProjectM.Terrain.MapMaker.MapMakerDefinition/ZoneArray zones3 = this.Zones

		    ProjectM.Terrain.MapMaker.Zone item = zones3.Item
		    UnityEngine.Color color = item.Color

		    UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit(color) //(Color c)
		    local4 += 1
		    local6[0] = color32
		    ProjectM.Terrain.MapMaker.MapMakerDefinition/ZoneArray zones4 = this.Zones
		endif
        
		UnityEngine.Texture2D customZonesTexture = this.CustomZonesTexture

		UnityEngine.Color32[] pixels32 = customZonesTexture.GetPixels32()
		System.Int32 length3 = pixels32.Length
		System.Byte[] local19 = new System.Byte[length3]
		System.Int32 length4 = pixels32.Length

		if (local4 >= length4)
            goto INSN_1811088E3
        endif
		UnityEngine.Color32 color322 = pixels32[local4]

		if (local4 < local6.Length)

		    if ("{il2cpp array field local6->}" == color322)
		        System.Int32 local22 = color322.rgba

		        if ("{il2cpp array field local6->}" == local22)
		            System.Int32 local23 = color322.rgba

		            if ("{il2cpp array field local6->}" == local23)
                        goto INSN_1811088C3
                    endif
		        endif
                
		        local4 += 1
		    endwhile
            
		    goto INSN_181108D15
            
		    System.Int64 local24 = 255

		    INSN_1811088C3:
		    local4 += 1
		    local4. = local24

		    INSN_1811088E3:
		    UnityEngine.Texture2D customZonesTexture2 = this.CustomZonesTexture

		    System.Int32 width = customZonesTexture2.width
		    System.Int32 length5 = local19.Length

		    if (local4 >= length5)
                goto INSN_181108A2E
            endif

		    if ( != 255)
                goto INSN_181108A25
            endif
		    System.Int32 1 = 1

		    if (1 >= width)
                goto INSN_1811089A0
            endif
		    System.Int32 length6 = local19.Length
		    System.Int32 1 = 1
		    local4 -= local4
		    System.Byte local29 = local19[]

		    if (local29 != constant42)
                goto INSN_181108982
            endif
		     += 1
		    System.Int32 0 = 0
		endwhile
        
		goto INSN_181108D5B
        

		INSN_181108982:

		..ctor(local29) //(T value)

		if ( != 0)
            goto INSN_1811089FB
        endif

		INSN_1811089A0:

		if (local4 <= 0)
            goto INSN_181108A20
        endif
		System.Int32 length7 = local19.Length
		System.Int32 -1 = 4294967295
		local4 -= local4
		System.Byte local31 = local19[]

		if (local31 != constant49)
            goto INSN_1811089DD
        endif
		System.Int32 0 = 0
		endwhile
    
		goto INSN_181108D7B
    
		local4 += 1
		local4 += 1

		INSN_1811089DD:

		..ctor(local4) //(T value)

		if ( == 0)
        goto INSN_181108A20
    endif

		INSN_1811089FB:

		System.Byte value = .Value
		local4. = value
		local4 += 1

		INSN_181108A20:
		local4 += 1

		INSN_181108A25:
		local4 += 1

		INSN_181108A2E:

		System.String string = System.String.Format("Zone result: Invalid: {0} Fixed: {1}", local35, local36) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)
		UnityEngine.Texture2D customZonesTexture3 = this.CustomZonesTexture

		System.Int32 width2 = customZonesTexture3.width
		UnityEngine.Texture2D customZonesTexture4 = this.CustomZonesTexture

		System.Int32 height = customZonesTexture4.height
		UnityEngine.Texture2D mapTexture = this.MapTexture
		width = height

		System.Int32 width3 = mapTexture.width
		UnityEngine.Texture2D mapTexture2 = this.MapTexture

		System.Int32 height2 = mapTexture2.height
		System.Int32 local48 = height2 * width3
		System.Byte[] local49 = new System.Byte[local48]
		ulong local50 = 0
		System.Int32 length8 = local49.Length

		if (local50 >= length8)
        goto INSN_181108BCA
    endif
		System.Int32 local58 = local50 * width2
		local48 += local58
		local50 += 1
		System.Byte local59 = local19[local48]
		local50. = local59

		INSN_181108BCA:
		local48 = length8
		UnityEngine.Color32[] local60 = new UnityEngine.Color32[local48]

		while (local50 < local60.Length)
		System.Byte byte = local49[local50]

		[instruction error - managed method being called is null]
		local50 += 1
		local60[0] = local50
		endwhile
    
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor()

		texture2D.name = "CustomZoneIdTexture"

		[instruction error - managed method being called is null]

		.Apply()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	System.Void CreateRevealTexture(System.Byte[] zonesIds, System.Int32 width, System.Int32 height, ProjectM.MapZoneMaskAsset mapZoneMask)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<System.IDisposable> list = new System.Collections.Generic.List`1<System.IDisposable>()

		list..ctor()
		System.Int32 3 = 3

		..ctor()

		list.Add()
		ulong local9 = 0
		System.Int32 3 = 3
		System.Int32 length = zonesIds.Length

		..ctor(length, 3, local9) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		list.Add()

		Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.MapMaker.MapMakerDefinition/ConverToBitmaskJob>(local5) //(T jobData)

		if (this.Reveal_Downsample > local6)
		    width -= Run
		    width = height
		    width -= Run
		    System.Int32 local11 = width * width
		    ulong local13 = 0
		    System.Int32 3 = 3

		    ..ctor(local11, 3, local13) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		    Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.MapMaker.MapMakerDefinition/DownsampleZoneBitsJob>()

		    list.Add()
		    System.Int64 local14 = 4
		    System.Object[] local15 = new System.Object[4]

		    if (local15 != 0)

		        if (local15 == 0)
                    goto INSN_1811085B9
                endif
		    endif
            
		    local15[0] = local15

		    if (local15 == 0)
                goto INSN_181108319
            endif

		    if (local15 == 0)
                goto INSN_1811085C9
            endif

		    INSN_181108319:
		    local15[1] = local15

		    if (local15 == 0)
                goto INSN_181108368
            endif

		    if (local15 == 0)
                goto INSN_1811085D9
            endif

		    INSN_181108368:
		    local15[2] = local15

		    if (local15 == 0)
                goto INSN_1811083B7
            endif

		    if (local15 == 0)
                goto INSN_1811085E9
            endif

		    INSN_1811083B7:
		    local15[3] = local15

		    System.String string = System.String.Format("Downsample from {0}x{1}to {2}x{3}", local15) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string) //(Object message)
		    height = width
		    local6 += 1
		endif
        
		Unity.Mathematics.int4[] local19 = new Unity.Mathematics.int4[local5]

		.CopyTo()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_181108567
        endif

		if (local6 >= local24)
            goto INSN_181108537
        endif
		local6 += local6
		local6 += 1

		INSN_181108537:
		  = local6.
		 += IDisposable
		local6 += 312
		local6 += constant98

		INSN_181108567:

		.Dispose()

		if (local26 != 0)
            goto INSN_181108645
        endif
		return

		INSN_1811085B9:

		INSN_1811085C9:

		INSN_1811085D9:

		INSN_1811085E9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	System.Void TestRevealZones(Unity.Mathematics.int4[] zoneMask, System.Int32 zoneMaskWidth, System.Int32 zoneMaskHeight, UnityEngine.Texture2D& outputTexture)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<System.IDisposable> list = new System.Collections.Generic.List`1<System.IDisposable>()

		list..ctor()
		ulong local8 = 0
		System.Int32[] revealedZonesTest = this.RevealedZonesTest
		System.Int32 length = revealedZonesTest.Length

		while (local6 < length)
		    System.Int32 int32 = revealedZonesTest[local6]
		    local6 += 1
		endwhile
        
		goto INSN_181109560
        
		local6 += 1
		local6 += 1
		local6 += 1

		INSN_181109560:

		..ctor()

		list.Add(local6) //(T item)
		System.Int32 3 = 3

		..ctor()

		list.Add()

		Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.MapMaker.MapMakerDefinition/RevealZonesJob>(local5) //(T jobData)

		Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.MapMaker.GaussianBlurJob>(local5) //(T jobData)
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor()
		System.Int32 1 = 1

		texture2D.wrapMode = 1
		ulong local24 = 0
		ulong local25 = 0

		texture2D.SetPixelData<System.Byte>(local5, local25, local24) //(NativeArray`1 data, Int32 mipLevel, Int32 sourceDataStartIndex)

		texture2D.Apply()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_181109807
        endif

		if (local6 >= local30)
            goto INSN_1811097D7
        endif
		local6 += local6
		local6 += 1

		INSN_1811097D7:
		  = local6.
		 += IDisposable
		local6 += 312
		local6 += constant59

		INSN_181109807:

		.Dispose()

		if (local32 != 0)
            goto INSN_181109868
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_181109868:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	System.Void .ctor()
		ProjectM.Terrain.MapMaker.MapMakerDefinition/ZoneArray zoneArray = new ProjectM.Terrain.MapMaker.MapMakerDefinition/ZoneArray()

		zoneArray..ctor()
		this.Zones = zoneArray
		UnityEngine.Gradient gradient = new UnityEngine.Gradient()

		gradient..ctor()
		this.HeightGradient = gradient
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]
		ulong local8 = 0
		this.Collision_Color = local5

		[instruction error - managed method being called is null]
		ulong local10 = 0
		this.Road_Color = local8

		[instruction error - managed method being called is null]
		ulong local12 = 0
		this.Water_Color = local10

		[instruction error - managed method being called is null]
		this.Road_BlurQuality = 10
		this.Road_BlurSize = 20
		this.Abyss_Color = local12
		this.Road_BlurDirection = 20

		UnityEngine.Color black = UnityEngine.Color.black
		this.Road_OutlineWidth = 1
		this.Abyss_HorizontalBlurQuality = 100
		this.Road_OutlineColor = constant27
		this.Abyss_HorizontalBlurSize = 200
		this.Abyss_BlurQuality = 10
		this.Abyss_BlurSize = 20

		UnityEngine.Color black2 = UnityEngine.Color.black
		ulong local18 = 0
		this.Abyss_OutlineWidth = 4
		this.FXAA_Threshold = 0.0625
		this.Abyss_OutlineColor = constant29
		this.FXAA_RelativeThreshold = 0.125
		this.Reveal_Downsample = 4
		this.Reveal_BlurSigma = 4
		System.Int32[] local19 = new System.Int32[local18]
		this.RevealedZonesTest = local19

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	UnityEngine.Texture2D <End>g__toTexture2D|43_0(UnityEngine.RenderTexture rTex, ProjectM.Terrain.MapMaker.MapMakerDefinition/<>c__DisplayClass43_0& cpp2il__autoParamName__idx_1)

		System.Int32 width = rTex.width

		System.Int32 height = rTex.height
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor()

		[instruction error - managed method being called is null]

		System.String name = base.name

		System.String string = System.String.Concat(name, "_Texture") //(String str0, String str1)

		texture2D.name = string

		System.Int32 width2 = rTex.width

		System.Int32 height2 = rTex.height
		ulong local17 = 0

		[instruction error - managed method being called is null]
		ulong local20 = 0
		ulong local22 = 0

		texture2D.ReadPixels(local17, local22, local20) //(Rect source, Int32 destX, Int32 destY)

		texture2D.Apply()
		return texture2D
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.MapMakerDefinition
	static System.Boolean <CreateZonesTexture>g__TryGetZoneIdFromColor|44_0(UnityEngine.Color32 color, System.Byte& id, ProjectM.Terrain.MapMaker.MapMakerDefinition/<>c__DisplayClass44_0& cpp2il__autoParamName__idx_2)
		ulong local3 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		while (local3 < )
		    System.Int32 local4 = color.rgba

		    if ( == local4)
		        System.Int32 local5 = color.rgba

		        if ( == local5)
                    goto INSN_1811098F0
                endif
		    endif
            
		    local3 += 1
		endwhile
        
		goto INSN_1811098FA
        
		id.m_value = local3
		return True

		INSN_1811098FA:
		ulong local6 = 0
		return local6
		throw new System.NullReferenceException()


