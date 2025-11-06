> - Self instance
> - Method argument
> - Actuall Local variable
> - Injection callback

> top = not init yet

> Example for ChunkProviderGenerate's provideChunk:

> locals: { 'yf', int, int, '[B', 'lm', top, top, 'InjectionCallback' }

> - yf = ChunkProviderGenerate obfuscated name
> - int(Method argument 1) = chunkX
> - int(Method argument 2) = chunkY
> - [B(Local variable 1) = Chunk Data Array
> - lm = Chunk Instance
> - top(not init 1) = this.worldObj.getWorldChunkManager().temperature
> - top(return value?) = possibly return value
> - InjectionCallback = ClassTransformer's equivalent of that mixin thing