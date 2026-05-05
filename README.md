# PropertyTaxDemo.java
import java.util.ArrayList;
import java.util.Scanner;

// ===================== BUILDING CLASS =====================
class Building {

    private String streetAddress;
    private double squareFeet;

    public Building() {
        streetAddress = "";
        squareFeet = 0;
    }

    public Building(String streetAddress, double squareFeet) {
        this.streetAddress = streetAddress;
        this.squareFeet = squareFeet;
    }

    public String getStreetAddress() {
        return streetAddress;
    }

    public double getSquareFeet() {
        return squareFeet;
    }

    public void setStreetAddress(String streetAddress) {
        this.streetAddress = streetAddress;
    }

    public void setSquareFeet(double squareFeet) {
        if (squareFeet >= 0)
            this.squareFeet = squareFeet;
    }

    public String toString() {
        return "Building Address: " + streetAddress +
               "\nSquare Feet: " + squareFeet;
    }
}

// ===================== PARCEL CLASS =====================
class Parcel {

    private String parcelId;
    private double acres;
    private String zoningType;
    private Building building;

    public Parcel() {
        parcelId = "";
        acres = 0;
        zoningType = "residential";
        building = new Building();
    }

    public Parcel(String parcelId, double acres, String zoningType, Building building) {
        this.parcelId = parcelId;
        this.acres = acres;
        this.zoningType = zoningType;
        this.building = building;
    }

    public double calculateYearlyTax() {

        double landTax;
        double rate;
        double sqft = building.getSquareFeet();

        if (zoningType.equalsIgnoreCase("commercial")) {
            landTax = acres * 2000;
            rate = (sqft < 4000) ? 1.0 : 1.5;
        } else {
            landTax = acres * 500;
            rate = (sqft < 2000) ? 0.5 : 0.75;
        }

        return landTax + (sqft * rate);
    }

    public String toString() {
        return "\n----------------------" +
               "\nParcel ID: " + parcelId +
               "\nAcres: " + acres +
               "\nZoning: " + zoningType +
               "\n" + building +
               "\nTax: $" + String.format("%.2f", calculateYearlyTax()) +
               "\n----------------------";
    }
}

// ===================== MAIN PROGRAM =====================
public class PropertyTaxDemo {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);
        ArrayList<Parcel> parcels = new ArrayList<>();

        String choice = "yes";

        while (choice.equalsIgnoreCase("yes")) {

            System.out.print("Enter Parcel ID: ");
            String id = input.nextLine();

            System.out.print("Enter acres: ");
            double acres = Double.parseDouble(input.nextLine());
            if (acres < 0) acres = 0;

            System.out.print("Enter zoning (residential/commercial): ");
            String zoning = input.nextLine();

            System.out.print("Enter building address: ");
            String address = input.nextLine();

            System.out.print("Enter building square feet: ");
            double sqft = Double.parseDouble(input.nextLine());
            if (sqft < 0) sqft = 0;

            Building b = new Building(address, sqft);
            Parcel p = new Parcel(id, acres, zoning, b);

            parcels.add(p);

            System.out.print("Add another parcel? (yes/no): ");
            choice = input.nextLine();
        }

        double total = 0;

        System.out.println("\n==============================");
        System.out.println("        PARCEL REPORT");
        System.out.println("==============================");

        for (Parcel p : parcels) {
            System.out.println(p);
            total += p.calculateYearlyTax();
        }

        if (parcels.size() > 0) {
            System.out.println("\nAverage Tax: $" +
                    String.format("%.2f", total / parcels.size()));
        }

        input.close();
    }
}
