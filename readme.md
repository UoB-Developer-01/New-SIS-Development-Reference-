This is a guide for working with UOB backend services that covers the following sections:

- Development Workflow
- Environment Setup
- Project Structure

## Development Workflow

- Navigate to a service repo: https://qpc-dev.visualstudio.com/UOB_V3/
- Clone branch /master/uat
- Create a feature branch
- Copy test appsetting into project
- Make code changes
- Merge changes into /master/uat
- Contact remote team to deploy merged changes to UAT
- For deployment into production, share feature branch name and service/solution name with remote team.

![alt text](media/alt_text.png)

## Environment Setup

Install business and endpoint handler templates

![alt text](media/alt_text_1.png)

![alt text](media/alt_text_2.png)

Using them:

![alt text](media/alt_text_3.png)

![alt text](media/alt_text_4.png)

<!-- Optional:

![alt text](image-3.png) -->

 
## Project Structure

Projects inside the solution

- **Application:** contains business
- **WebAPI:** contains endpoints

![alt text](media/alt_text_5.png)

### Application

In Application the most important folder is the **Business** folder. It contains module folders, e.g. StudentRequests. each module folder contains two subfolder, command and query. 

- **Query** contains business for endpoints realted to POST operations
- **Command** contains business for endpoints related to GET operations

Adding a business handler to either of these folders, will add four files

- **MyService.cs**: Write business here
- **MyService.IContract.cs**: Do not touch
- **MyService.Input.cs**: Copy model as in endpoint
- **MyService.Output.cs**: Copy model as in endpoint

> The default injected database service in **MyService.cs** is read/write you can switch it to read only using **Ctrl+Space**.
> ![alt text](media/alt_text_6.png)

### WebApi

In WebApi the most important folder is the **EndPoints** folder. It contains module folders, e.g. StudentRequests. each module folder contains two subfolder, command and query. 

- **Query** contains endpoints realted to GET operations
- **Command** contains endpoints related to POST operations

Adding an endpoint handler to either of these folders, will add one file with three code behind files

- **MyService.cs**: Write logic here (usually no need to add anything here)
    - **MyService.Mapper.cs**: Do not touch
    - **MyService.Request.cs**: Define input model
    - **MyService.Response.cs**: Define output model

> In the **MyService.cs** file and **MyService.Mapper.cs** files, use **Ctrl+.** to resolve using namespaces corresponding to the dependencies in the business project
