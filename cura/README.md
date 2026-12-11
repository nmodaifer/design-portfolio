# 💊 Cura Pharmacy — Pharmacy Dashboard (UI Design)

A clean, pastel web dashboard that helps a pharmacy branch manager see the day at a glance and keep medicine stock under control: sales, low stock, expiring medicines and the full inventory.

**Designer:** Noura Almodaifer  
**Tool:** Figma  
**Type:** Desktop web app UI concept (1440 × 1024)

![Cura overview dashboard](images/overview.png)

---

## The idea

Pharmacy systems are often busy and hard to read. Cura keeps the important things up front, such as what sold today, what is running out and what is about to expire, so the manager can act quickly. It's inspired by my ERP Systems course project on implementing Odoo (Sales, Purchase and Inventory) for a pharmacy.

## Screens

### Overview
Four summary cards (today's sales, orders, low stock, expiring in 30 days), a weekly sales chart with today highlighted, top sellers, a low stock table with one-click **Reorder**, and medicines expiring soon.

### Inventory
![Cura inventory screen](images/inventory.png)

Filter tabs with counts (in stock, low stock, out of stock, expiring soon), search by name, SKU or batch, category, supplier and expiry filters, and a full medicine table showing batch and expiry, stock level, price and a color-coded status.

## Visual style

- **Palette:** soft lilac and butter yellow on a very light lilac background, with mint, rose and lilac for statuses.
- **Type:** *Plus Jakarta Sans* throughout. It's clean and modern, and easy to read in tables.
- **Shapes:** 20px rounded cards, 12px controls, pill-shaped status labels and very soft shadows.

| Color | Hex |
| --- | --- |
| Background | `#F7F5FB` |
| Ink | `#2E2A3B` |
| Lilac | `#C8B6F2` |
| Lilac deep | `#6D4FC2` |
| Butter | `#FBE39A` |
| Butter deep | `#9A7410` |
| Mint (in stock) | `#2E8A5F` |
| Rose (alerts) | `#C2475A` |

## Design system

Colors and corner radii are saved as Figma variables. Reusable components:

- **KPI card:** editable label, value and badge, with a swappable icon.
- **Status pill:** one component with four variants (In stock, Low stock, Out of stock, Expiring soon).
- **Inventory row:** editable name, SKU, category, batch, expiry, stock and price, with a nested status pill.

![Cura components](images/components.png)

## Notes

- Cura Pharmacy is a made-up brand. All medicines, numbers and suppliers are sample data.
- This is a design concept; it is not a built app.
