```
Processor: AbstractProcessor<Decam>
   Processor(ExposureMetaData<Decam>)
     configurates processor from metadata
     eg, readding in cross talk coefficients, bias
     coefficients.

   process(Exposure<Decam>)
     calls C3 or C3equiv to do the processing.
     modifying data in place.
```
 - processor objects are specific to surveys;
 - this is enforced with the ```<Decam>``` template
 - reusable parts goes to C3!
 - captures different logics in surveys. Eg.
    in BOK, old images has no overscan, thus
    we need two Processors, NoOverScan and regular.
    PipeLine will figure out which processors to use
    based on ExposureMetaData<Bok>

```
Pipeline<Decam>: creating pipelines that can be ran?
    Pipeline(ExposureMetaData<Decam>)
       creates a pipeline based on the meta data (eg,
       which quirky version of the processor to use)

    run(ExposureData<Decam)
```
 - subclassing for different versions of pipelines?

```
Exposure<Decam>: the distributed exposure data (DExposure a better name?)
    Image<float> local_image
    Image<float> local_invvar
    Image<int> local_flags
    MPI_Comm comm

    Exposure(ExposureMetaData<Decam>, MPI_Comm)
        loads local data of the Exposure; 
        knows about data partition. 
```

```
ExposureMetaData<Decam>: header, but with overriden values from database
    sections
    vector<ccdnum:hdunum> 
    etc...
```
 

```
MetaDatabase<Decam>: Meta data database
    getExposureMetaData(primarykey, ignore_override)
       creates an ExposureMetaData object. 
```

- No need for chip objects?

