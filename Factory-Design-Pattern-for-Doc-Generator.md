- An interface that represents the common functionality and contract for all input or output plugins. For example:
```ts
interface DocPlugin {
  process(data: any): Promise<any>;
}
```

- Separate classes that implement the DocPlugin interface for each input or output plugin. Each class should provide its specific implementation for the process method. For example:
```ts
class PdfInputPlugin implements DocPlugin {
  async process(data: any): Promise<any> {
    // Implement logic to process PDF input
  }
}

class ImageOutputPlugin implements DocPlugin {
  async process(data: any): Promise<any> {
    // Implement logic to process image output
  }
}

// Implement other plugins similarly

```

- A factory service that is responsible for creating and returning the appropriate plugin based on the user's selection. The factory service should be injected with all available plugins and provide a method to retrieve the desired plugin. For example:
```ts
@Injectable()
export class DocPluginFactory {
  constructor(
    @Inject('PdfInputPlugin') private pdfInputPlugin: DocPlugin,
    @Inject('ImageOutputPlugin') private imageOutputPlugin: DocPlugin,
    // Inject other plugins similarly
  ) {}

  getPlugin(pluginType: string): DocPlugin {
    switch (pluginType) {
      case 'pdf':
        return this.pdfInputPlugin;
      case 'image':
        return this.imageOutputPlugin;
      // Add more cases for other plugins
      default:
        return null;
    }
  }
}
```

- Registering the plugins and the factory as providers, using appropriate tokens to distinguish between different plugins. For example:
```ts
@Module({
  providers: [
    DocPluginFactory,
    {
      provide: 'PdfInputPlugin',
      useClass: PdfInputPlugin,
    },
    {
      provide: 'ImageOutputPlugin',
      useClass: ImageOutputPlugin,
    },
    // Register other plugins similarly
  ],
})
export class AppModule {}
```

> The factory will handle the instantiation and management of the plugins, allowing users to use any plugin without much effort while maintaining consistency.

## Example on how to leverage the plugin factory in a controller to process input and generate output using the selected plugins:
- Define the input and output plugins:
```ts
// Input plugins
class PdfInputPlugin implements DocPlugin {
  async process(data: any): Promise<any> {
    // Implement logic to process PDF input
    return 'Processed PDF input';
  }
}

class CsvInputPlugin implements DocPlugin {
  async process(data: any): Promise<any> {
    // Implement logic to process CSV input
    return 'Processed CSV input';
  }
}

// Output plugins
class ImageOutputPlugin implements DocPlugin {
  async process(data: any): Promise<any> {
    // Implement logic to generate image output
    return 'Generated image output';
  }
}

class PdfOutputPlugin implements DocPlugin {
  async process(data: any): Promise<any> {
    // Implement logic to generate PDF output
    return 'Generated PDF output';
  }
}
```

- Create the plugin factory:
```ts
@Injectable()
export class DocPluginFactory {
  constructor(
    @Inject('PdfInputPlugin') private pdfInputPlugin: DocPlugin,
    @Inject('CsvInputPlugin') private csvInputPlugin: DocPlugin,
    @Inject('ImageOutputPlugin') private imageOutputPlugin: DocPlugin,
    @Inject('PdfOutputPlugin') private pdfOutputPlugin: DocPlugin,
  ) {}

  getPlugin(pluginType: string): DocPlugin {
    switch (pluginType) {
      case 'pdf-input':
        return this.pdfInputPlugin;
      case 'csv-input':
        return this.csvInputPlugin;
      case 'image-output':
        return this.imageOutputPlugin;
      case 'pdf-output':
        return this.pdfOutputPlugin;
      default:
        return null;
    }
  }
}
```

- Create the controller:
```ts
@Controller('doc')
export class DocController {
  constructor(private readonly docPluginFactory: DocPluginFactory) {}

  @Post('/generate')
  async generateDoc(
    @Body('inputPlugin') inputPlugin: string,
    @Body('outputPlugin') outputPlugin: string,
    @Body('data') data: any,
  ) {
    const inputDocPlugin = this.docPluginFactory.getPlugin(inputPlugin);
    const outputDocPlugin = this.docPluginFactory.getPlugin(outputPlugin);

    if (!inputDocPlugin || !outputDocPlugin) {
      throw new NotFoundException('Invalid input or output plugin.');
    }

    // Process input using input plugin
    const processedInput = await inputDocPlugin.process(data);

    // Generate output using output plugin
    const generatedOutput = await outputDocPlugin.process(processedInput);

    return generatedOutput;
  }
}
```

- Register plugins and factory in a module:
```ts
@Module({
  controllers: [DocController],
  providers: [
    DocPluginFactory,
    {
      provide: 'PdfInputPlugin',
      useClass: PdfInputPlugin,
    },
    {
      provide: 'CsvInputPlugin',
      useClass: CsvInputPlugin,
    },
    {
      provide: 'ImageOutputPlugin',
      useClass: ImageOutputPlugin,
    },
    {
      provide: 'PdfOutputPlugin',
      useClass: PdfOutputPlugin,
    },
  ],
})
export class AppModule {}
```

In this example, the DocController exposes a generateDoc endpoint that accepts the input plugin, output plugin, and data as request body parameters. The controller injects the DocPluginFactory to retrieve the appropriate input and output plugins based on the provided plugin names. It then uses the plugins to process the input data and generate the desired output.