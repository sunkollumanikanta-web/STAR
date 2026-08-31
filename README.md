# STAR
website for my student community
import { Navbar } from "@/components/Navbar";
import { Footer } from "@/components/Footer";
import { HeroSection } from "@/components/sections/HeroSection";
import { AboutPreview } from "@/components/sections/AboutPreview";
import { ProgramsPreview } from "@/components/sections/ProgramsPreview";
import { CommunitySection } from "@/components/sections/CommunitySection";
import { CTASection } from "@/components/sections/CTASection";
import { StatsCounter } from "@/components/sections/StatsCounter";
import { MissionMap } from "@/components/sections/MissionMap";


const Index = () => {
  return (
    <div className="min-h-screen bg-background pt-16">
      <Navbar />
      <main>
        <HeroSection />
        <AboutPreview />
        <StatsCounter />
        <MissionMap />
        <ProgramsPreview />
        <CommunitySection />
        <CTASection />
      </main>
      <Footer />
    </div>
  );
};

export default Index;
