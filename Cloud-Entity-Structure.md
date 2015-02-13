### Example

```
public class Permission extends RecordRequest {

    private int code;
    private String description;
    private Institution institution;

    public Permission(int code, String description, Institution institution) {
        this.code = code;
        this.description = description;
        this.institution = institution;
    }

    public int getCode() {
        return code;
    }

    public void setCode(int code) {
        this.code = code;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public Institution getInstitution() {
        return institution;
    }

    public void setInstitution(Institution institution) {
        this.institution = institution;
    }

   
    @Override
    public String toString()  {
        StringBuilder sb = new StringBuilder();
        sb.append("class Record {\n");
        sb.append("  description: ").append(description).append("\n");
        sb.append("  institution: ").append(institution).append("\n");
        sb.append("}\n");
        return sb.toString();
    }
}

```